# Grounding a model's rules

A model's contract says more than the specification: schema keywords the spec
leaves implicit, business rules, an access policy, seed cases and what each should
get. A finding against such a rule is only as good as the rule. On adopting a
model's contract, the core decides what each rule rests on, its **grounds**, and
holds the seed cases to the rules they name. A rule that rests on what the code or
the operation states is `stated`, and a finding against it is a defect. A rule that
rests on an assumption is `assumed`, and a finding against it is an
[LLM suspicion](protocol/run-detail.md#llm-suspicions), reported apart and never
counted as a defect.

This page covers a model's contract. A hand-written fixture contract is taken at
its word: none of the checks below apply to it
([ADR-201](adr/inference.md#adr-201)).

## Why a rule is taken as assumed { #downgraded }

The model says, for every rule, `{"basis": "stated", "quote": "..."}` or
`{"basis": "assumed"}`. The core never trusts the word `stated`: a rule the model
calls stated and the core cannot back is taken as assumed, with
`grounds.downgraded` saying why. A quote that does not hold is also noted, with a
`producer_notes[]` entry of kind
[`unverified_quote`](protocol/vocabularies.md#producer-note-kind). The rule stays in
the contract.

| `downgraded` | The rule |
| --- | --- |
| `no_quote` | Came without a quote, or without any grounds. |
| `quote_not_found` | Quotes text that is not in the code or the operation the model was shown. |
| `quote_unrelated` | A schema keyword whose quote names neither its field nor its value, or the attributes of an access policy whose quote leaves one unnamed ([below](#attributes)). |
| `pattern_on_transformed` | An input rule's pattern that the quoted code matches against the field transformed, never as it is sent ([below](#pattern-on-transformed)). |
| `attribute_not_stated` | The attributes a `role_only` policy requires, quoted from the code and not from the operation's description or summary ([below](#attributes)). |
| `contradicted_by_seed` | An input rule a seed case of the same contract, expecting acceptance, breaks; the case is taken as assumed with it. |
| `contradicted_by_bounds` | A seed case expecting rejection whose every value keeps the bounds its own contract declares. |

How a quote is found, and where its `origin` points, is on
[ADR-201](adr/inference.md#adr-201); the two contradictions are on
[ADR-219](adr/inference.md#adr-219). What a finding shows of its grounds is on
[Run detail](protocol/run-detail.md#grounds).

## A pattern the code checks on a transformed field { #pattern-on-transformed }

A handler often normalizes a field before it validates it: it trims an IBAN and
upper-cases it, strips the dashes from a card number, lower-cases an email. A model
that reads `IBAN.fullmatch(iban.replace(" ", "").upper())` and writes the input rule
"`iban` matches `^[A-Z]{2}[0-9]{2}[A-Z0-9]{11,30}$`" quotes the code faithfully, and
still states a rule the server does not enforce: the server accepts
`" gb82 west 1234 5698 7654 32"`, and every such request would read as a broken
rule. The core takes such a rule as **assumed**, `downgraded`
`pattern_on_transformed`, and keeps its quote and its `origin`, since the quote was
found and only what it shows does not hold
([ADR-243](adr/inference.md#adr-243)).

### When the rule is taken as assumed

Every one of these holds:

1. **The rule.** A business rule of class `input_constraint`, its basis `stated`,
   with a quote found in the code (a quote found only in the operation is the
   spec's word, and the server checks the field as it is sent).
2. **Its claim.** It holds at least one `matches` node on a bare field reference,
   reached through `and`, `or`, `not` or a conditional's branches, and it names that
   field nowhere else, in any node of the rule (`field_references`, from the
   engine's facade, lists every place a rule names a field). A rule that also
   bounds the field's length, compares it, rounds it, aggregates it or uses it in
   other arithmetic says more than its pattern, and keeps its grounds.
3. **No declared pattern.** The operation the model was shown declares no
   `pattern` for a field of that name, in a schema property or a parameter, and no
   annotation in the code declares one on a name of that field
   (`iban: str = Field(pattern=...)`, `constr(pattern=...)` or `regex=`, written
   there or in a type it names). A declared pattern is checked on the field as sent.
4. **The code never matches it raw.** No regex match in the code reads the field
   as it was sent, directly or through a local name, a call that hands it on
   unchanged (`str`, `cast`, `get_secret_value`, `encode`, `decode`), or a helper it
   is passed to.
5. **The code matches it transformed, against the quoted pattern.** Some regex
   match reads the field through a function or a method called on it
   (`.strip().upper()`, `normalize(iban)`), and its pattern is the one the quote
   shows: the quote names the pattern's variable, sits on the line that defines or
   matches it, or the pattern is the rule's own, anchors aside.

A rule with several pattern claims is taken as assumed only when every one of them
meets these conditions.

### How the code is read

- Only the Python blocks the model was shown (files ending `.py`) are read, with
  Python's own parser. Code in another language matches nothing, so its rules keep
  their grounds. When one Python block does not parse, no rule of the contract is
  taken as assumed for this reason.
- A regex match is `re.fullmatch`, `re.match` or `re.search` (or one of them
  imported by name), or `.fullmatch`, `.match` or `.search` called on a pattern
  `re.compile` made.
- The field is read from the request the handler receives: a parameter of the
  handler named like the field, or an attribute, key or `.get` of that name on one
  of its parameters (those a framework injects with `Depends` or `Security` aside),
  and the value a validator declared for the field (`field_validator("iban")`)
  receives. A call hands the request or the field on to the one function of that
  name in the code shown. Names compare across `snake_case` and `camelCase`.

Anything else, or code the core cannot follow, leaves the rule as the quote
grounded it: the check only ever moves a rule from `stated` to `assumed` when the
code shows the transformation. Code nested too deep or too complex for the parser
(it raises `RecursionError` or `MemoryError`) moves no rule of the contract. Any
other error is not taken for unreadable code and is raised.

## Attributes an access policy requires { #attributes }

A `role_only` policy may require attributes besides a role: an `admin` who is also
`verified` ([Execution modes](../specforge-engine/execution-modes.md#required-attributes)).
A caller holding the role without the attribute is crossed, and its success is a
defect. That defect is only as good as the attribute, so the core grounds the
attributes apart from the roles, in `required_attributes.grounds`, and a
`required_attribute` finding rests on those grounds alone.

**An attribute founds a defect only from what the operation publishes.** Code that
reads `user.is_verified` near a handler may not gate the endpoint on it the way the
contract reads it: the check may sit in another branch, log, or guard a different
action. What the operation's own description or summary says, the API promises
([ADR-250](adr/inference.md#adr-250)).

| The model's quote for the attributes | `basis` | `downgraded` |
| --- | --- | --- |
| Found in the operation's description or summary, on whole words, and naming each attribute | `stated` | `null` |
| Found only in the code shown | `assumed` | `attribute_not_stated`, its `origin` kept |
| Found, but leaving an attribute unnamed | `assumed` | `quote_unrelated` |
| Not found, or no quote | `assumed` | `quote_not_found`, `no_quote` |

A quote **names** an attribute when it holds every word of it, in any order, or an
identifier that spells it whole, the name read as an identity declares it (trimmed,
lower-cased, one leading `is_` or `has_` dropped): *"Only verified staff may set
flags"* names `is_verified`. Each downgrade is noted `unverified_quote`. An
author's attributes, in a fixture contract, rest on the author's word.

**An assumption is never a reason to verify less.** When the attributes are
`assumed` and no identity holding one of the roles declares every one, the run sets
them aside and crosses the endpoint by its roles alone, with an engine warning that
the report does not carry. Attributes the operation states, which no identity
holds, leave the endpoint unprobed with `required_attribute_unheld`.

## Seed cases and the rule they name { #seed-cases }

A seed case may name, in `rule`, the `id` of the business rule it puts to the
test; the request that sends it judges that rule first
([Business rules](../specforge-engine/business-rules.md#seed-cases)). On adoption,
after the contract's rules and cases have been pruned, each case that names a rule
is held to it ([ADR-242](adr/inference.md#adr-242)):

| The case | What adoption does | `producer_notes[].kind` |
| --- | --- | --- |
| Names an id no rule of the contract has (the model wrote no rule by that id, or the rule was left out), or one several rules share | Keeps the case, naming no rule | [`unresolved_rule`](protocol/vocabularies.md#producer-note-kind) |
| Expects `accepted`, and the input rule it names decides its values break it | Leaves the case out | [`contradicted_by_its_rule`](protocol/vocabularies.md#producer-note-kind) |
| Expects `rejected`, and the input rule it names decides its values keep it | Leaves the case out | `contradicted_by_its_rule` |
| Anything else | Keeps the case as written | — |

Only a decided verdict contradicts a case. A rule its values alone cannot decide (a
field the case leaves out, a value of another type), a response rule, and a case
that expects nothing never do. A case left out counts in the endpoint's
`contract_usage.dropped_before_run` as a `seed_case`; an unresolved name loses no
item. A case that names no rule is judged on its own, and can still downgrade a rule
it contradicts (`contradicted_by_seed`).

A case that expects no outcome is still sent, and is left to the other oracles:
its `contract_usage` item says `unjudged_because`
[`no_expectation`](protocol/vocabularies.md#unjudged-reason).

## Where to change what

| To change | Where |
| --- | --- |
| How a model's rule is grounded, and the reasons it is downgraded | `services/fuzz/grounding/policy.py`, `services/fuzz/grounding/table.py` |
| Where a quote for attributes is looked for, and when it names them | `locate_quote_in_prose`, `services/fuzz/grounding/quotes.py`; `names_every_attribute`, `services/fuzz/grounding/relevance.py` |
| Which rules a transformed field takes as assumed | `services/fuzz/grounding/transformed.py` |
| Which calls are regex matches, and which patterns a quote shows | `services/fuzz/grounding/pattern_matches.py` |
| How the request's field is followed through the code | `services/fuzz/grounding/field_reads.py`, `services/fuzz/grounding/python_blocks.py` |
| How a seed case is held to its rule | `services/fuzz/grounding/seed_rules.py` |
