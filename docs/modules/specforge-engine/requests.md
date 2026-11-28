# Requests: zones, wires and intent

A request the engine sends is built in two halves. The compiler turns each
request zone into a strategy that draws the zone's values, and names the one field
a draw poisons. The runtime assembles one draw per zone into a payload, writes it
onto the wire for its zone and media type, and carries what the request was drawn
to test (its **intent**) to the oracles, the trace and the replay. This page
follows a request through both halves. How a single field becomes a strategy is
on [Strategy compiler](strategy-compiler.md); how the run sends and judges it is
on [Engine internals](engine-internals.md).

```mermaid
graph LR
    spec["EndpointSpec<br/>path · query · header<br/>BodySpec"] --> zone["compile_zone<br/>compile_body"]
    zone --> part["CompiledRequestPart<br/>CompiledBody<br/>(strategies, poisoning_phases)"]
    part --> merged["merged_strategy_for_phase<br/>one zone poisoned, the rest valid"]
    merged --> draw["ZoneDraw per zone"]
    draw --> payload["ZonedPayload<br/>+ RequestIntent"]
    payload --> inj["ContextInjector<br/>reserved headers · body encoder"]
    inj --> bp["RequestBlueprint<br/>intent · body · media_type"]
    bp --> res["ExecutionResult"]
    res --> ora["ResponseContext.intent<br/>→ oracles"]
    res --> tr["TracedRequest<br/>phase · poisoned_zone · poisoned_field · poisoned_family"]
    tr --> rh["rehydrate_request<br/>→ replay"]
```

## Zones and their wires

`RequestZones` holds the three parameter zones as `ParamMap`s (`path`, `query`,
`header`) and the body as a `BodySpec`. Each zone carries values a different way,
and that decides what a server can tell apart. `ZoneWire` names the three ways,
and `zone_wire(zone, media_type)` picks one
([ADR-117](adr/compiler.md#adr-117)):

| `ZoneWire` | Zones | What it carries |
|---|---|---|
| `STRUCTURED` | a body with a JSON media type, or none | types and `null`, as such |
| `TEXT` | query, header, a body of any other media type (form, multipart, `text/*`) | every value as text; `None` is the field left out |
| `SEGMENT` | path | text that can be neither empty nor left out |

A media type is JSON when its essence is `application/json` or ends in `+json`
(`is_json_media_type`, exported by the facade).

## Alphabets

A string draws its characters from one `TextAlphabet`, chosen by the zone and the
phase it is compiled for ([ADR-114](adr/compiler.md#adr-114)):

| Zone | `valid` | every other phase |
|---|---|---|
| `header` | `WIRE_SENDABLE`: printable ASCII without space, `0x21`–`0x7E` | `WIRE_SENDABLE` |
| `query`, `path` | `PRINTABLE`: no control, surrogate or unassigned character | `OPEN` |
| `body` | `OPEN`: every code point but the surrogates | `OPEN` |

The body stays open on purpose: a control character is legal inside a JSON
string. The tables are `VALID_TEXT_ALPHABET`, `NON_VALID_TEXT_ALPHABET` and
`TEXT_ALPHABET_BY_PHASE` in `strategy_compiler/constants.py`.

## What a valid draw holds

The valid phase compiles each zone as a fixed dictionary: the required parameters
in every draw, each optional one in some. A path segment is always present. The
`mutation` and `semantic` phases send every parameter
([ADR-115](adr/compiler.md#adr-115)); a poisoning phase keeps the valid phase's
split for the fields it leaves valid.

**The minimal request comes first.** For every valid pass, `plan_passes` finds the
simplest payload the pass's strategy draws (`minimal_draw`, a Hypothesis `find`
under the shrink settings) and stores it first in `Pass.examples`, the explicit
examples a pass sends before it draws. The pass runs each as an explicit
`@example`, in order, so the minimal request is the first request sent. They count
toward the pass's share: the pass generates `share` minus their number, or runs only
its explicit examples when they fill it. A `boundary` pass carries its
[listed edges](#boundary-edges) the same way.

**A fixed share of draws is the spec's own.** A field that declares a `default` or
`examples` draws one of them, copied, in `SEED_SHARE_PERCENT` (20) of its valid
draws, and from its schema in the rest. `SchemaView.seeds` lists them, the
`default` first, each value once by `same_seed`. Seeds are not filtered through
the schema, and a field a poisoning phase poisons never seeds
([ADR-121](adr/compiler.md#adr-121)).

## One poisoned field per request

`boundary`, `invalid` and `attack` are the **poisoning phases**: each of their
requests draws exactly one field from the phase and every other field valid
([ADR-116](adr/engine.md#adr-116), [ADR-126](adr/compiler.md#adr-126)).
`mutation` draws the same way, one field varied and every other one valid, and
names that field as poisoned only when the mutated value provably breaks its
contract; a zone with no field to vary falls back to mutating every field, unjudged
([Field addressing](field-addressing.md#mutation-varies-one-field)).

- **Per zone.** The zone compiles a `one_of` of variants, one per field the phase
  can poison: that field poisoned, every other one valid, with the valid phase's
  required and optional split, plus any whole-zone variant the phase registers
  for that zone. In a JSON body, a field's variant is itself a choice between the
  field whole and one variant per leaf inside it
  ([Field addressing](field-addressing.md#every-leaf-of-a-json-body)). The draw is
  a `ZoneDraw(values, poisoned_field, attack_family)`, the poisoned field a
  `FieldPath`; outside a poisoned variant `poisoned_field` is `None`, and
  `attack_family` is set only when the drawn candidate carries one.
- **Per request.** `merged_strategy_for_phase` draws one zone that can poison the
  phase in its poisoned variant and every other zone valid.
- **Per endpoint.** A phase no zone can poison is not drawn: `phase_strategies`
  leaves it out and the pass is not planned.

Whether a field can be poisoned, and with what, is the phase's **candidates**,
declared where the phase is registered (`GenerationPhase.candidates`,
[ADR-124](adr/compiler.md#adr-124)). A candidate is a `PoisonCandidate(value,
attack_family)`; the compiler unwraps it into the field's value and the draw's
family. The compiled output records the result:
`CompiledRequestPart.poisoning_phases` names the phases whose strategy poisons one
of the zone's fields, and `CompiledEndpointStrategies.poisoning_phases` the phases
the endpoint's contract type poisons. The runtime reads those sets, never the
registry.

The built-in candidates:

| Phase | A field is poisonable when |
|---|---|
| `boundary` (`boundary_candidates`) | it is an `integer` or `number` with at least one edge inside the declared range and on the declared multiple, a `string` (its length edges), an `array` or an `object` |
| `invalid` (`invalid_candidates`) | its wire can tell at least one value apart from a valid one (below) |
| `attack` (`base_attack_candidates`, `hacker_attack_candidates`) | at least one attack payload of its type fits its declared shape ([ADR-128](adr/compiler.md#adr-128)); on a JSON body, the mass-assignment variant adds one branch with an undeclared privileged key at the top or inside one of the body's objects ([ADR-181](adr/compiler.md#adr-181)) |
| `mutation` (`base_mutation_candidates`, `hacker_mutation_candidates`) | one of its type's operators applies ([ADR-180](adr/compiler.md#adr-180)); a reserved header is never a candidate |

`invalid` offers, per wire:

| Candidate | `STRUCTURED` | `TEXT` | `SEGMENT` |
|---|---|---|---|
| a value of another type for a `string` | `integer`, `boolean` | — | — |
| text for an `integer`, `number` or `boolean` | any text | text no lenient server reads as the type | text no lenient server reads as the type |
| `""` below `minLength` | yes | yes | — |
| `None` | for an `integer`, `number`, `array` or `object` | only for a required parameter | — |
| a wrong `array` | another type; `[]` below `minItems` | `[item]` with an item its schema rejects | `[item]` with an item its schema rejects |
| a wrong `object` | another type | — | — |

Every wire also offers a string past `maxLength`, a text outside an `enum` and an
integer outside the declared range. A path string with no length or `enum`
constraint has no invalid candidate, nor does such a query or header string unless
it is required (its omission is the candidate). A string that declares a
`pattern` or a `format` adds the named probes that provably break it
([Proving a violation](provable-violation.md#probes-that-break-a-pattern-or-a-format)).

### Every listed boundary edge is sent once { #boundary-edges }

A drawn `boundary` example picks one field and one of its edges at random, so a
budget of a few dozen examples can miss the one edge that breaks an endpoint, and
send another twice. A `stateless` run therefore sends the edges it can list as
fixed requests before it draws
([ADR-246](adr/runners.md#adr-246)).

**The compiler lists them.** Each `CompiledRequestPart` publishes
`boundary_edges`, one `FieldEdges(path, values)` per field the `boundary` phase
poisons from a finite list, in the order the zone lists its fields (each leaf of a
body object, since its leaves stand in for it). The list is the phase's `edges`
for the field's contract (`boundary_edges`, `fields/default/boundary.py`), kept to
the values its wire can send:

| Field | Its listed edges |
| --- | --- |
| `integer` | the edges `boundary_candidates` samples: the word edges and each declared bound with its neighbours, inside the range and on the multiple, sorted |
| `number` | the same, from the float table of its format |
| `string` | the texts at its length bounds, then the near misses of a declared pattern |
| a union of scalars | every branch's list, branch after branch |
| `array`, `object`, `boolean`, `null` | none: an array or object edge is drawn, and the others have no edge |

**The fuzzer sends them first.** `planned_edges` (`runtime/fuzzers/stateless/edge_sends.py`)
orders them a round at a time: each field's next edge, in field order, taking each
field's distinct values from both ends inward (the last of its list, then the
first, then the one before the last, and so on), so an integer's largest and
smallest edges go out before any field's inner ones. It keeps as many as half of
the phase's examples (`EDGE_SHARE_OF_PHASE`, 0.5) and deals them across the
identities' `boundary` passes, each edge to one pass, as explicit examples within
that pass's share. Each edge is written on the endpoint's simplest valid request,
or, when that request has no place for the field (an optional field it leaves
out), on the zone's simplest valid draw that holds one. A field no such draw holds
within `HOLDER_SEARCH_EXAMPLES` (64) draws is searched for once per endpoint and
left to the drawn examples.

The request poisons that field and varies nothing else, so it is judged like a
drawn `boundary` example. The rest of the phase is drawn, varying what the edges'
simplest requests keep fixed. The phase sends as many requests as its budget, with
or without edges. Only a `stateless` run sends them (`StatelessFuzzer(...,
covers_edges=True)`); a `performance` run, which explores through the same fuzzer,
draws its whole `boundary` phase.

## The body

`BodySpec(media_type, required, root)` is the declared body as a whole
([ADR-122](adr/models.md#adr-122)). `fields` is derived from the root's
properties and is empty when the root is not an object. A required body makes its
root required.

- **An object root** compiles its fields as a zone.
- **Any other root** (an array, a string, a number) compiles as the single field
  `BODY_ROOT` (`"$"`): the draw is the value itself, and a poisoning phase poisons
  it under that name.
- **An optional body** is left out of some valid draws, as often as an optional
  parameter (`NO_BODY_DRAWN`), and never out of a poisoning draw.

`compile_body` returns a `CompiledBody`: the compiled part plus the `media_type`
and the `file_fields`, the object root's properties declared `format: binary`.

The producer picks the media type. The core's projection prefers
`application/json`, then any JSON media type, then the first one declared, and
takes that media type's own schema. A body that only an inferred contract
declares is JSON.

### Encoders

`runtime/http/body_encoders.py` writes the body for its media type. Two families
resolve first, by the media type's shape: every JSON media type, and every `text/*`
one. The other media types are looked up in `BODY_ENCODERS`, a closed table keyed
by the media type's essence:

| Media type | Client arguments | `Content-Type` sent | Unsendable when |
|---|---|---|---|
| JSON (`application/json`, any `+json`) | `json=` | the declared media type, as declared | the body holds a value JSON cannot encode |
| `application/x-www-form-urlencoded` | `data=`, each field as text | the declared media type | the body is not an object, or a field cannot be encoded |
| `multipart/form-data` | `files=`, every field as a part; only a file field carries a filename | none: the client writes it with the boundary | the body is not an object, has no field to send, or a field cannot be encoded |
| text (`text/plain`, `text/csv`, any `text/*`) | `content=`, the string encoded in the media type's `charset`, UTF-8 when it declares none | the declared media type, as declared | the body is not a string, or holds a character the charset cannot encode (an unknown charset included) |

On a form or multipart body a string goes as drawn and any other value as its JSON
text (`true`, `3`); an array field is sent once per non-null item. A media type with no encoder makes the request an
`unsendable_request` with the reason `no encoder for media type …`, never JSON in
disguise. Adding a media type is one row in that table, reviewed with the
input-validation oracle that reads the body back
([Extension guide](extension-guide.md#add-a-body-encoder)).

### `None` is "not sent"

On every wire, a value drawn as `None` stays off the wire. A body drawn as `None`
is sent as no body and without the body's `Content-Type`; a form or multipart field
drawn as `None` is left out; a query or header parameter drawn as `None` is left
out of the URL and the headers. A JSON body field drawn as `None` is sent as
`null`. A path value has no way to be left out: one drawn as `None`, an empty
array or an empty object spells an empty segment, and the request is unsendable.
`is_omitted_field` is the one rule the injector and the oracles read. The
blueprint records what went out, so the trace, the replay and every oracle see the
request as sent.

### A body left out { #optional-body }

An optional body counts as not sent, and so do the fields inside it, however required
they are within the body. A minimal request can therefore omit it and still conform to
its contract. A server that answers 400 or 422 to that request demands a body the spec
leaves optional, which is a `contract_completeness` finding of that endpoint, with or
without a produced contract.

### How a value is spelled { #how-a-value-is-spelled }

A value that is not a string is written as text on every wire but a JSON body
([ADR-185](adr/engine.md#adr-185)). `shared/wire/spelling.py` holds the one
spelling, read by the injector, the generator's filters and the oracles alike:

| Zone | How a value goes out |
| --- | --- |
| `query` | as httpx writes it: `true` and `false`, an array once per item |
| `path` | OpenAPI's `simple` style: each part spelled as in the query and percent-encoded, a comma inside it included; an array's items, or an object's keys each followed by its value, joined by literal commas |
| `header` | the same `simple` text, sent as one header |
| form, multipart | a string as drawn, any other value as its JSON text, an array once per item |

So `true` in a path is `/true`, `[1, 2]` is `/1,2`, and `{"a": 1}` in a header is
`a,1`. An array or object in a path or header is sent but cannot be read back
reliably (an item can hold a comma, a framework may not split a header), so
`input_validation` never judges it; the robustness and security oracles still do
([Proving a violation](provable-violation.md#reading-a-value-as-it-travels)).

## Reserved headers

Credential headers belong to the identities and `Content-Type` to the transport
([ADR-119](adr/engine.md#adr-119)). `reserved_for(config_headers, identity)` is the
lowercased names of the credentials (config and identity merged) plus
`Content-Type`, and `admit_generated_headers` drops a generated header with a
reserved name unless the intent poisons that very header.

| Header | Who sets it, lowest first |
|---|---|
| a credential | config → identity → the generated value, only as the poisoned field |
| `Content-Type` | the body's encoder, replacing a config one → the generated value, only as the poisoned field |

The identity keeps its label unless an admitted, poisoned header shadows one of
its own. A replay drops a traced reserved credential and refills it from the live
credentials, and keeps the traced `Content-Type`, which is the one that went out.
A state link that writes into a reserved header is a `StatefulLinkError` when the
stateful mode compiles its rule. The `auth` and `resilience` runners leave such an
endpoint unprobed with `link_target_reserved`, before sending anything
([Run depth](run-depth.md#a-link-into-a-reserved-header)).

## Where the intent lives

`RequestIntent(phase, poisoned, attack_family)` is frozen; `poisoned` is the
`FieldAddress(zone, field)` drawn outside its schema, or `None`, and a family
needs a poisoned field ([ADR-130](adr/engine.md#adr-130)). A nested field's
address carries its `FieldPath`
([Field addressing](field-addressing.md#a-fields-path)); the oracles read that.

| Holder | Field | Set by |
|---|---|---|
| `ZoneDraw` | `poisoned_field`, `varied_field`, `attack_family`, `observed_fields` | the compiled zone strategy |
| `ZonedPayload` | `intent` | `from_mapping`, from the zone draws; `with_field` keeps it |
| `RequestBlueprint` | `intent` (and `phase`, derived) | `ContextInjector.build` |
| `ResponseContext` | `intent` | the oracle context, from the result's blueprint |
| `TracedRequest` | `phase`, `poisoned_zone`, `poisoned_field`, `poisoned_family` (default `None`); the `intent` property reconstructs the value | the recorder |

The oracles read the intent, never the phase: the input-validation oracle judges
the field it names against the field's declared schema
([Engine internals](engine-internals.md#how-input-validation-is-judged)), and the
security oracles judge what the response gives away for that field, the
reflected-payload one gated on its `attack_family`. The contract-completeness
oracle speaks only when the intent names no poisoned field
([Engine internals](engine-internals.md#how-contract-completeness-is-judged)).
