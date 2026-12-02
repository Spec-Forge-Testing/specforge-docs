# Handshake and versioning

`hello` is the first request of every session. Any other operation before it is
refused `HANDSHAKE_REQUIRED`.

```json
{"jsonrpc":"2.0","id":1,"method":"hello","params":{"protocol_version":"0.2.12"}}
```

The response carries the protocol version, the server's identity, what this
build can do, the whole operation catalog, the vocabulary findings are reported
in, and the options a run can be asked for:

```json
{"jsonrpc":"2.0","id":1,"result":{
  "protocol_version":"0.2.12",
  "server":{"name":"specforge-core","version":"…","frozen":false},
  "capabilities":{…},
  "catalog":{…},
  "vocabulary":{…},
  "fuzz_options":{…}
}}
```

## Capabilities

| Field | Type | Declares |
| --- | --- | --- |
| `events` | bool | The core emits progress notifications |
| `event_kinds` | list of strings | The `kind`s **this build actually emits** — where `infra_failure` and `target_down` show up or not, depending on the engine |
| `cancellation` | bool | The core honors `$/cancelRequest` |
| `max_in_flight` | int or null | Concurrent operations allowed: the size of the core's worker pool, `8`. A ninth request waits in the queue until a worker frees, and a `$/cancelRequest` reaches it there. `null` would mean no ceiling |
| `storage` | bool | The core keeps what it is given. `false` for a core with no store: it keeps no run (`fuzz` and `run_pipeline` still answer their report, with a warning), lists the builtin presets alone and refuses `save_preset` and `delete_preset` ([Saved presets](presets.md#the-operations)), so a client can hide saving before it is refused |
| `payload` | object | `inline_max_bytes`, `file_handoff` (bool), `pagination` (bool) |

The whole handshake is **derived, not declared**: `event_kinds` is exactly what
the build's operations emit, `cancellation` is true when any operation reads a
cancellation token, the catalog is the same one `describe` publishes, the
vocabulary is read from the engine's registry, and the fuzz options are derived
from the engine's strategy profiles and runner traits.

## Vocabulary { #vocabulary }

`vocabulary` lists every closed vocabulary a finding is reported in, each value
with the label a frontend shows for it, so a client renders findings without a
table of its own. `describe` carries the same object beside `catalog`. The schema
lists it among the result's required fields.

| Key | Items | What it lists |
| --- | --- | --- |
| `categories` | `{value, label, summary}` | Every [`category`](vocabularies.md#category), in the engine's declaration order; `summary` is the kind of defect it holds. Plain strings to a client that asked for a version before `0.2.5` |
| `severities` | `{value, label, summary}` | Every [`severity`](vocabularies.md#severity), most severe first; `summary` is the defects it holds. Plain strings to a client that asked for a version before `0.2.5` |
| `invariants` | `{value, label, category, severity, rule_source, description, summary}` | Every invariant the engine checks, in registry order, the order that breaks ties within one severity. `rule_source` is `intrinsic` (the invariant states its rule, which `description` carries) or `declared` (the contract states it; `description` is `null`). `summary` is one sentence for a person on what a finding of it means, never `null` |
| `truncation_reasons` | `{value, label}` | Every [`truncation.reason`](vocabularies.md#truncation-reason) |
| `target_down_verdicts` | `{value, label}` | Every [`target_down_verdict`](vocabularies.md#target-down-verdict) |
| `finding_states` | `{value, label}` | Every [state](vocabularies.md#finding-state) a finding is reported in: `confirmed`, `llm_suspicion`, `flaky`, `unverified`, `refuted` |
| `unprobed_reasons` | `{value, label}` | Every [`unprobed_reason`](vocabularies.md#unprobed-reason) |
| `tenant_probe_skips` | `{value, label}` | Every [`tenant_probe_skipped`](vocabularies.md#tenant-probe-skipped), in declaration order |
| `untried_reasons` | `{value, label}` | Every [`unconfirmed_findings[].untried`](vocabularies.md#untried-reason) of the report document, in declaration order |
| `hold_reasons` | `{value, label}` | Every value of [`held_back_by`](vocabularies.md#hold-reason) |
| `exclusion_dispositions` | `{value, label}` | The core's own: every [`producer_exclusions[].disposition`](vocabularies.md#producer-exclusion-disposition), plus `aborted`, a failed contract that stopped the run |
| `signal_causes` | `{value, label, remedy}` | The core's own: every [`run.signal_causes`](vocabularies.md#signal-causes) value, in the order they render, each with a label short enough for a verdict line and a `remedy`, one sentence on the next thing to do about it |
| `attack_families` | `{value, label, summary}` | Every [attack family](vocabularies.md#attack-family) a request's `attack_family` or a strategy's `attack_families` names, in declaration order, with a one-sentence `summary` of the payloads it sends |
| `oracle_needs` | `{value, label}` | Every [`oracle_need`](vocabularies.md#oracle-need), in declaration order: what a response must come with before an invariant can be judged on it |
| `producer_note_kinds` | `{value, label}` | The core's own: every [`producer_notes[].kind`](vocabularies.md#producer-note-kind), in declaration order |
| `nothing_verified_causes` | `{value, label}` | The core's own: every `data.cause` of [`NOTHING_VERIFIED`](errors.md#nothing-verified), in declaration order |
| `contract_item_kinds` | `{value, label, summary}` | The core's own, mirroring the engine's: every [`contract_usage.items[].kind`](vocabularies.md#contract-item-kind), with a `summary` of the part of a contract it is |
| `unexercised_reasons` | `{value, label, summary}` | The core's own, mirroring the engine's: every [`contract_usage.items[].unexercised.reason`](vocabularies.md#unexercised-reason), in their order of precedence, with a `summary` in plain words |
| `unjudged_reasons` | `{value, label, summary}` | The core's own, mirroring the engine's: every [`contract_usage.items[].unjudged_because`](vocabularies.md#unjudged-reason), in their order of precedence, with a `summary` in plain words |
| `unexercised_details` | `{reason, value, label, summary}` | The core's own, mirroring the engine's: every closed-vocabulary [`unexercised.detail`](vocabularies.md#unexercised-detail) with no list of its own, those of `witness_not_found` and `never_judged`. Looked up by the pair (`reason`, `value`): the same token can mean different things under two reasons. A pair a client does not know reads as the raw token |
| `identity_standings` | `{value, label}` | Every [`run.identities[].standing`](vocabularies.md#identity-standing), in declaration order |
| `unchecked_reasons` | `{value, label}` | Every [`run.identities[].unchecked_reason`](vocabularies.md#unchecked-reason), in declaration order |
| `credential_outcomes` | `{value, label}` | Every [`outcome`](vocabularies.md#credential-outcome) of a `credential_lost` event, in declaration order |
| `session_dispositions` | `{value, label}` | Every [`endpoints[].ends_session.disposition`](vocabularies.md#ends-session), in declaration order |
| `session_ending_sources` | `{value, label}` | Every [`endpoints[].ends_session.source`](vocabularies.md#ends-session), in declaration order |

Every list but `exclusion_dispositions`, `signal_causes`, `producer_note_kinds`,
`nothing_verified_causes`, `contract_item_kinds`, `unexercised_reasons`,
`unjudged_reasons` and `unexercised_details` comes from the engine
([ADR-148](../../specforge-engine/adr/findings.md#adr-148)). Without the engine
the object is present with those lists empty, never missing.

## Fuzz options { #fuzz-options }

`fuzz_options` lists the execution modes and their runner variants, the
strategies, the producers, what each strategy changes against `default` in each
variant under each producer, what each variant can find and who meets what it
needs, and the presets a client chains, each term with its label and summary.
`describe` carries the same object, and the schema requires it in `hello`. Its
keys, the effects matrix and how it is derived are on
[Fuzz options](fuzz-options.md).

## Versioning { #versioning }

**The core serves a range within its own series.** A client is served when its
`protocol_version` has the core's `major.minor` and a patch between a declared
floor and the core's own. Each part compares as a number, never as text:
`0.1.10` is newer than `0.1.9`. This core speaks `0.2.12` and serves `0.2.0`
up to `0.2.12`: no `0.1.x` client is served. It always answers `hello` with its
own version, and a frontend ignores the keys it does not know.

Anything else — another series, a patch outside the range, or a
`protocol_version` that is not `major.minor.patch` — is refused
`PROTOCOL_VERSION_MISMATCH`. Its `data` carries `expected` (the core's version),
`oldest` (the floor) and `received` (what the client sent); its message names
the range served. The frontend aborts.

**How a version moves.** An additive change — a new operation, an optional
parameter, a result field, an event kind, an error code — bumps the patch. A
breaking change — a rename, a removal, a type change, a parameter made required
— bumps the minor.

**Why there is a floor.** A patch that breaks inside a series raises the floor
to itself, so no client older than it is handed keys it cannot read; `0.1.5`
did that inside the `0.1` series. When the minor moves, the floor returns to
`.0`: the `0.2` series starts at `0.2.0` with the floor there
([ADR-094](../adr/protocol.md#adr-094), [ADR-189](../adr/protocol.md#adr-189)).

## Lifecycle { #lifecycle }

The frontend launches the core, does the handshake, works, and on exit sends
`shutdown` and waits for its answer.

- **`shutdown` drains.** The core cancels every operation still running — each
  answers on its own, exactly as after a
  [`$/cancelRequest`](events.md#cancellation) — waits for them to settle, then
  answers `{"ok": true}` last and exits without reading another line. The answer
  is the signal that the pipe can be dropped.
- **EOF cancels the same way.** If the frontend dies without warning, or closes
  stdin right after its last request, the core detects **EOF on stdin**,
  cancels what is still running, waits, and exits on its own. A script piped
  into the core keeps stdin open until its answers have arrived; closing it
  early cancels what has not finished.
- **What cannot be cancelled runs to its end.** An operation whose catalog
  entry says `cancellable: false` (`load_contract`, `diagnose`, `get_run`,
  `apply_fix_plan`, …) still running at that point completes before `ok`
  arrives.

`hello` and `shutdown` are requests like any other — each carries an `id` and
gets its own response — but neither is a catalog operation, so `describe` lists
neither. See [ADR-095](../adr/protocol.md#adr-095).

## Changelog

The report document that `fuzz`, `replay` and `run_pipeline` answer with is
`schema_version` 1.33. The protocol's own README holds the full entry for each
version; the lines below are the summary.

- **0.2.12** — A run says what an unconfirmed finding's re-send answered and why
  one was not retried, waits for a target that went down before leaving what it
  found unverified, confirms a read another tenant reached, flags a password field
  or another identity's credential a response returns, and sends some endpoints
  again with what the run created or listed. An identity can declare attributes or
  act in every tenant, and a `role_only` policy can require attributes. **Additive
  on the wire, with semantic changes**: this core serves `0.2.0` up to `0.2.12`. It
  ships with report `1.33` and the contracts kernel `0.10.0`
  ([ADR-248](../../specforge-engine/adr/runners.md#adr-248) to
  [ADR-251](../../specforge-engine/adr/runners.md#adr-251)).
    - *Added:* `resend` on each entry of the report document's
      `unconfirmed_findings`: what sending a `flaky` finding's own request again got
      back when it did not reproduce, `{status_code, latency_ms, error}`; its
      `summary` ends with what that re-send answered. It is not a control: `control`
      stays `null` there ([Run detail](run-detail.md#resend)).
    - *Added:* `untried` on each entry of the report document's
      `unconfirmed_findings`, and `vocabulary.untried_reasons`: why an `unverified`
      finding with neither `control` nor `resend` was not retried
      ([`untried`](vocabularies.md#untried-reason)). `get_run` and `get_finding`
      carry neither field, and say what they hold at the end of the `summary`.
    - *Added:* `endpoints[].tenant_probe_skipped`, in `get_run` and the report
      document, and `vocabulary.tenant_probe_skips`: why `auth` crossed an endpoint
      that qualifies for the probe from another tenant without sending it,
      [`no_tenant_pair` or `resource_unprovisioned`](vocabularies.md#tenant-probe-skipped).
    - *Added:* `all_tenants = true` on an identity of the identities file, instead
      of a `tenant`: a platform-wide account, never crossed as another tenant.
      Declaring both on one identity is `IDENTITIES_INVALID`
      ([Tenant isolation](../../specforge-engine/tenant-isolation.md#all-tenants)).
    - *Added:* `attributes` on an identity of the identities file, a list of names
      read trimmed, lower-cased and without one leading `is_` or `has_`; a blank or
      repeated name is `IDENTITIES_INVALID`
      ([core REPL reference](../../../user-guide/cli-reference.md#commands)).
    - *Added:* `required_attributes` (`{names, grounds}`) on a contract's
      `role_only` policy. A valid identity holding one of the roles without every
      attribute is crossed: its success is an `access_control` finding with
      `rule_id` `required_attribute` and `observation.expected` keys `attributes`
      and `missing_attributes`
      ([Execution modes](../../specforge-engine/execution-modes.md#required-attributes)).
    - *Added:* `unprobed_reason`
      [`required_attribute_unheld`](vocabularies.md#unprobed-reason): identities
      hold one of the roles, but none declares every attribute the contract states.
      Attributes a model's contract only assumes, which no identity holding a role
      declares, are set aside and the endpoint is crossed by its roles alone.
    - *Added:* `grounds.downgraded` `attribute_not_stated`: attributes a model's
      `role_only` policy requires, quoted from the code and not from the operation's
      description or summary, are `assumed`
      ([Grounding a model's rules](../grounding.md#attributes)).
    - *Added:* `producer_notes[].kind`
      [`union_refinement_dropped`](vocabularies.md#producer-note-kind): what a model
      gave a field the spec declares as a union of scalars was dropped.
    - *Added:* `sensitive_data_exposure` flags a `format: password` field a `2xx`
      returns (`format_password.response.<field>`) and a credential of another
      identity a `2xx` returns its caller (`foreign_credential`); the invariant's
      `summary` says both
      ([Secrets in responses](../../specforge-engine/secrets-in-responses.md)).
    - *Added:* a `stateless` run sends some endpoints again once the exploration is
      over: a body field naming a created resource set to a value the run created,
      and the read of one item at a key its collection's listing returned
      ([Execution modes](../../specforge-engine/execution-modes.md#revisits)).
    - *Added:* the HTML report says why a replay verdict is `inconclusive`, in a
      "Why inconclusive" column.
    - *Changed:* a read from another tenant is `confirmed` when its answer names the
      resource, its control at another id is refused (`403`, `404` or `410`) and the
      read, sent again, breaches again with the same status; a write stays
      `unverified`
      ([Tenant isolation](../../specforge-engine/tenant-isolation.md#controls)).
    - *Changed:* a re-send answered `403` where the finding's own request got
      neither `401` nor `403` leaves the finding `unverified`, not `flaky`
      ([Findings](../../specforge-engine/findings.md#states)).
    - *Changed:* a `stateless` or `performance` run cut `target_down` waits up to 30
      seconds for the target to answer again before leaving its findings
      unverified ([Findings](../../specforge-engine/findings.md#target-down)).
    - *Changed:* an endpoint is `unresponsive_endpoint` once its minimal valid
      request goes unanswered three times, each after a longer wait, within a
      per-run wait budget
      ([Endpoints that never answer](../../specforge-engine/unresponsive-endpoints.md#decision)).
    - *Changed:* confirming a finding tries the members of its group taking their
      identities in turn, and up to six of them while every miss was a re-send
      answered with another status, where it stopped at two
      ([Findings](../../specforge-engine/findings.md#signature)).
    - *Changed:* in a `stateless` run, a control sent under another caller asks the
      next valid identity, up to three, while each is refused access
      ([Control requests](../../specforge-engine/control-requests.md#peer)).
    - *Changed:* a comparison between two different numbers, one a float, no
      further apart than binary arithmetic may move them leaves the rule undecided
      ([Business rules](../../specforge-engine/business-rules.md#float-noise)).
    - *Changed:* an unconfirmed finding's `summary` says how many times the run
      observed it ("observed 3 times").
    - *Changed:* a top-level request field whose schema is empty (`{}`) takes any
      value and no longer keeps its endpoint out of the run.
    - *Changed:* a field a schema of the endpoint declares `format: password` is
      redacted (`***`) in a finding's reproducer and evidence, in an unconfirmed
      finding's `observed_payload`, and in a replay's `exchange`
      ([Findings](../../specforge-engine/findings.md#redaction)).
    - *Fixed:* a request that died on a kept-alive connection the server had
      already closed is sent again once, at once.
    - *Fixed:* a `null` a request sets no longer counts among the values a
      rejection may refuse as already taken.

- **Report 1.33** — Additive; it ships with protocol `0.2.12`. Adds `resend` and
  `untried` on each entry of `unconfirmed_findings`, `tenant_probe_skipped` on each
  endpoint, the `unprobed_reason` value `required_attribute_unheld`, the
  `grounds.downgraded` value `attribute_not_stated`, the `producer_notes[].kind`
  value `union_refinement_dropped`, the `access_control` rule `required_attribute`
  with its `expected` keys `attributes` and `missing_attributes`, and the
  `sensitive_data_exposure` rules `format_password.response.<field>` and
  `foreign_credential`. A finding or an endpoint stored before they were kept reads
  `resend`, `untried` and `tenant_probe_skipped` as `null`.

- **0.2.11** — A run reaches more of the API and reports what it found there more
  precisely: fields of several scalar types are fuzzed as unions, each listed
  boundary edge is sent, an endpoint that never answers is a finding, a stored
  secret a response returns is a finding even when declared, and an analysis's
  replay says why a verdict is inconclusive. A business rule can read the request,
  round, count days and name one element of an array; an access policy can admit
  several roles; a seed case names the rule it tests; and `auth` probes a resource
  from another tenant. **Additive on the wire**: this core serves `0.2.0` up to
  `0.2.11`. It ships with report `1.32` and the contracts kernel `0.9.0`
  ([ADR-229](../../specforge-engine/adr/models.md#adr-229) to
  [ADR-247](../../specforge-engine/adr/models.md#adr-247)).
    - *Added:* invariant `unresponsive_endpoint` (category `crash`, severity
      `high`, intrinsic) in `vocabulary.invariants` and in the `stateless`
      variant's `invariants`, and the `truncation.reason`
      [`endpoint_unresponsive`](vocabularies.md#truncation-reason): a `stateless`
      endpoint whose minimal valid request, sent twice, goes unanswered within the
      request timeout while the API answers its liveness probe is one finding, its
      `observation.observed` the milliseconds waited, and the run goes on with the
      other endpoints ([Endpoints that never answer](../../specforge-engine/unresponsive-endpoints.md)).
      In a `performance` run the same hang is still `infrastructure_abort`.
    - *Added:* [`inconclusive_reason`](vocabularies.md#inconclusive-reason) beside
      each verdict of an analysis's replay, in the `replay` answer's
      `replay.verdicts` and `replay.defect_verdicts`, in `get_run`'s
      `replay.defect_verdicts` and in the report document's replay: `null` unless
      the verdict is `inconclusive`, with two values only such a replay gives,
      `not_sent` and `reduced_fidelity`. It is stored with the verdict, so a
      replay opened later says it too.
    - *Added:* a seed case may name the business rule it tests, in `rule`; the
      request that sends it judges that rule first. On adopting a model's
      contract, a `rule` no single rule answers to is dropped, with a
      `producer_notes[]` entry of `kind`
      [`unresolved_rule`](vocabularies.md#producer-note-kind), and a case the input
      rule it names decides against what it expects is left out, with one of
      `kind` `contradicted_by_its_rule`
      ([Grounding a model's rules](../grounding.md#seed-cases)).
    - *Added:* `grounds.downgraded` `pattern_on_transformed`: a model's input rule
      whose pattern the quoted code matches only against the field transformed is
      `assumed`, noted `unverified_quote`, and its `origin` is kept
      ([Grounding a model's rules](../grounding.md#pattern-on-transformed)).
    - *Added:* when the identities declare tenants, `auth` probes an
      `authenticated` endpoint acting on a resource the run creates from another
      tenant: a success is an `access_control` finding with `rule_id`
      `tenant_isolation` and `observation.expected` keys `creator`, `tenant` and
      `caller_tenant`, `unverified` or `refuted` by its controls, never `confirmed`
      ([Tenant isolation](../../specforge-engine/tenant-isolation.md)). Without
      two tenants sharing a role, no such probe is sent.
    - *Added:* a business rule's `field_ref` may read the sent request,
      `"source": "request"`, in a `response_invariant`; it is judged only on a
      request sent as declared that poisons nothing, and an observed value read
      from it is keyed `request:<path>` in `observation.observed`
      ([Business rules](../../specforge-engine/business-rules.md#request)).
    - *Added:* the rule node `round` (`value`, `digits` `0` to `12`, default `0`),
      half to even, which leaves a tie undecided; and `-` between two ISO 8601
      moments of one shape (two dates, two date-times without a zone, or two with
      one), which gives the days from the right one to the left one, and leaves
      the rule undecided between moments of different shapes
      ([Business rules](../../specforge-engine/business-rules.md#arithmetic)).
    - *Added:* a field path of a business rule, a seed case or an attack hint may
      name an array element by its index (`lines.0.quantity`, or
      `lines[0].quantity`, which the core reads as the same path)
      ([Field addressing](../../specforge-engine/field-addressing.md#indexes)).
    - *Added:* `observation.expected.roles`, a list, in an `access_control`
      finding of a `role_only` policy: the roles any one of which admits a caller.
      `observation.expected.role` is still sent when the policy names exactly one
      role, and is absent when it names several
      ([ADR-247](../../specforge-engine/adr/models.md#adr-247)).
    - *Changed:* `unjudged_because`
      [`no_expectation`](vocabularies.md#unjudged-reason), first in
      `vocabulary.unjudged_reasons`: a seed case sent that expects no outcome says
      so, where it was `null`; its `judged_against_expects` stays `false`.
    - *Changed:* a field declared as a union of scalars, a scalar `anyOf` or an
      OpenAPI 3.1 list of scalar types (`"type": ["number", "string"]`), is fuzzed
      as that union: its values are drawn from every branch, its invalid values
      break every branch, and a value of it, in a request or a response, conforms
      when some branch takes it
      ([Fields of several types](../../specforge-engine/scalar-unions.md)). An
      endpoint with such a list of types is explored, where it counted `excluded`
      with a `reason` starting `unsupported schema construct`; an `anyOf` types
      its field. A list naming a type that is no scalar (`["string", "object"]`),
      and `oneOf`, keep their reading.
    - *Changed:* in a `stateless` run, the `boundary` phase first sends, as fixed
      requests, the boundary edges listed for each field: each field's outermost
      edges first, then inward, the fields in turn, up to half of the phase's
      examples, dealt across the identities' passes so each is sent once. Each
      edge is set on the simplest valid request, or on the simplest valid draw
      holding the field; a field no draw holds is left to the drawn examples. The
      rest of the phase is drawn, and the phase sends as many requests as its
      budget ([Requests](../../specforge-engine/requests.md#boundary-edges)).
    - *Changed:* `==` and `!=` between a list or an object and a scalar other than
      `null` leave the rule undecided, where they read as unequal. A
      `semantic_property` finding recorded on such a comparison no longer
      reproduces on a replay: its rule is left undecided.
    - *Changed:* a business rule compares and aggregates (`sum`, `avg`, `min`,
      `max`) numeric texts as the numbers they spell, and leaves undecided an
      equality between two spellings of one amount (`"747.0"` and `"747.00"`). A
      `semantic_property` finding recorded on two such texts read as unequal no
      longer reproduces on a replay.
    - *Changed:* a `role_only` access policy names `required_roles`, a list any one
      of which admits a caller; a contract written with the single
      `required_role` is still read, as a list of one. `unprobed_reason`
      `required_role_unheld` is set when no declared identity holds any of them.
    - *Changed:* `sensitive_data_exposure` also reports a stored secret, such as a
      password hash or a private key, that a `2xx` of an endpoint declaring a
      response returns, declared in its schema or not, as a non-empty text not
      made only of mask characters (`****`, `xxxx`), under the rule
      `stored_secret.response.<key>`; `vocabulary.invariants` says so in its
      `summary` ([Secrets in responses](../../specforge-engine/secrets-in-responses.md)).
    - *Changed:* a `replay` or a `replay_finding` whose identity's declared login
      the target refuses answers [`IDENTITY_REJECTED`](errors.md#identity-rejected)
      with a `login_*` `cause`, as a run does, not `EXECUTION_FAILED`.
    - *Changed:* in a `stateless` run, the final round of the operations that end
      the session gives each of them to one live identity, round-robin, when no
      live identity can renew its credential once more: none declares a login, or
      each that does has been retired or used up its renewals by the time that
      operation is reached. When the one an operation fell on is only refused
      access (`401` or `403`) over its first five examples there, the next live
      identity sends the rest of them, judged alike
      ([Operations that end the session](../../specforge-engine/session-endings.md#spread)).
    - *Changed:* the operation a `credential_lost` event names in `after`, and a
      retired identity's `suspect`, is the last write that succeeded before the
      credential died on an operation known to end the session, under any
      identity; only when there is none, the last that succeeded under that
      identity, then under any.
    - *Changed:* the inference prompt asks for response rules, refusal transitions,
      seed cases that name their rule, and the access policy the authorization code
      enforces under every profile; with the kernel's vocabulary, this moves the
      contract cache's key, so each cached contract is inferred once more
      ([The contract cache](../inference.md#the-contract-cache)).

- **Report 1.32** — Additive; it ships with protocol `0.2.11`. Adds the invariant
  `unresponsive_endpoint`, the `truncation.reason` `endpoint_unresponsive`, and
  `inconclusive_reason` on each entry of `replay.verdicts` and
  `replay.defect_verdicts`; a report written before `1.32` has none. Adds the
  `producer_notes[].kind` values `unresolved_rule` and `contradicted_by_its_rule`,
  the `grounds.downgraded` value `pattern_on_transformed`, the `unjudged_because`
  value `no_expectation`, the `access_control` rule `tenant_isolation` with its
  `expected` keys `creator`, `tenant` and `caller_tenant`, and the `request:` keys
  of a business rule's `observed`. A `role_only` finding's `expected` carries
  `roles`, a list, and still `role` when the policy names exactly one.

- **0.2.10** — A run looks after each identity's session: it checks every
  credential before its first request, tells when one dies mid-run, logs an
  identity in again when it declares how, and otherwise goes on without it; an
  operation that ends the session runs after the rest, or never when the project
  says so. **Additive on the wire**: this core serves `0.2.0` up to `0.2.10`. It
  ships with report `1.31`
  ([Identities and sessions](../../specforge-engine/sessions.md),
  [ADR-224](../../specforge-engine/adr/sessions.md#adr-224) to
  [ADR-228](../../specforge-engine/adr/sessions.md#adr-228)).
    - *Added:* error [`IDENTITY_REJECTED`](errors.md#identity-rejected): a run
      whose identity's credential, or login, the target refuses is refused before
      its first request, and before its contracts are produced when it has a
      producer. `data`: `identity`, `endpoint`, `status`, `cause`.
    - *Added:* event [`credential_lost`](events.md#the-event-catalog) (`identity`,
      `outcome`, `after`, `after_identity`), with `vocabulary.credential_outcomes`;
      the `truncation.reason` [`credentials_lost`](vocabularies.md#truncation-reason);
      the signal cause `identities_retired`; and
      [`coverage.endpoints_never_succeeded`](vocabularies.md#endpoints-never-succeeded),
      the targeted endpoints that got ten responses or more and no `2xx` or `3xx`,
      which informs without degrading the run.
    - *Added:* [`run.identities[]`](vocabularies.md#run-identities) in the report
      document and `get_run`, with `vocabulary.identity_standings` and
      `vocabulary.unchecked_reasons`; never a credential value.
    - *Added:* [`endpoints[].ends_session`](vocabularies.md#ends-session)
      (`{disposition, source}` or `null`), with `vocabulary.session_dispositions`
      and `vocabulary.session_ending_sources`; a contract's risk may say
      `ends_session`, and an operation nobody judged is assumed from its method and
      names.
    - *Added:* config group `sessions`, with
      [`sessions.operations`](../configuration.md#the-options): `"<METHOD> /path"`
      to `last`, `skip` or `keep`, refused `INVALID_PARAMS` for a key not written
      that way, a value outside the three, or an operation the contract lacks.
    - *Added:* hold reason [`skipped_by_project`](vocabularies.md#hold-reason),
      second in `vocabulary.hold_reasons` and in every mode's `holds_back`:
      `allow_side_effects` does not lift it, `holds_lifted_by` lifts every hold but
      it, and a saved preset that keeps `allow_side_effects` still lists it.
      `NOTHING_VERIFIED`'s `data.option` and the `degraded_signal`'s
      `details.option` name `sessions.operations` beside `parameter`.
    - *Added:* [`propose_login`](operations.md#propose-login) (family `contract`),
      and an identity's `login` block in the identities file; a run logs it in
      before its first request in every mode, `replay` included.
    - *Added:* `producer_notes[].kind` `declared_login_unseeded`; a declared login
      is sent as the seed case `declared_login.<label>` with its secrets as
      `specforge-secret(/<label>/<field path>)` references resolved only on the wire.
    - *Changed:* a run watches each identity's credential and renews or retires it
      when its witness is refused; a retired identity sends nothing more, and its
      findings stay `unverified` while the rest is confirmed.
    - *Changed:* the operations marked `last` run after the rest when an identity
      sends a credential, behind a re-check of the identities.
    - *Changed:* a replay logs an identity in again where the recorded run renewed
      its session.
    - *Changed:* the engine keeps no cookies between requests, and a credential the
      run knows is blanked (`***`) from every response it keeps whose request did
      not send it, and from a replay's captured server log.

- **Report 1.31** — Additive; it ships with protocol `0.2.10`. Adds
  `run.identities`, `endpoints[].ends_session`, the `truncation.reason`
  `credentials_lost`, the signal cause `identities_retired`,
  `coverage.endpoints_never_succeeded`, the `held_back_by` value
  `skipped_by_project`, and
  the `producer_notes[].kind` `declared_login_unseeded`.
- **0.2.9** — A model's contract is read for what it can back: a rule it does
  not ground, or that its own seed cases contradict, is an LLM suspicion, and a
  transition the specification does not allow is left out. **Additive on the
  wire**: this core serves `0.2.0` up to `0.2.9`. It ships with report `1.30`.
    - *Changed:* a contract a model wrote that grounds none of its rules no longer
      reads as if each were stated: every rule of it is `assumed`, `downgraded`
      `no_quote`, and a finding that rests on one is an LLM suspicion
      ([ADR-219](../adr/inference.md#adr-219)).
    - *Added:* `grounds.downgraded` `contradicted_by_seed`: an `input_constraint`
      that a seed case of the same model contract expecting acceptance decidedly
      breaks, and that case, are both `assumed`; and `contradicted_by_bounds`: a
      seed case expecting rejection whose every value keeps its field's declared
      bounds, and provably its type, `pattern` and `format`, and no other input
      rule rejects, is `assumed`; the fields with no bound keep their values only
      when each keeps its field's type and one coherent accepted case of the same
      contract sends all of them as they are, without being the rejected case
      repeated whole
      ([ADR-219](../adr/inference.md#adr-219)).
    - *Fixed:* a `pattern`, or a business rule's `matches`, with a nested
      repetition, such as a usual email pattern, is judged on texts of up to
      10 000 characters within a bounded amount of work, instead of never; a
      lookaround, `\b` or `\B` beside such a repetition, an octal escape such as
      `\01`, or a pattern too large or too deeply nested still leaves it unjudged
      ([ADR-221](../../specforge-engine/adr/findings.md#adr-221)).
    - *Added:* `producer_notes[].kind` `contradicted_by_spec`: a model's
      transition expecting a success status the specification does not declare
      for its follow-up, while it declares another one there, is dropped instead
      of reporting the declared status as a broken transition; a follow-up
      declaring `2XX` or `default` never contradicts one
      ([ADR-219](../adr/inference.md#adr-219)).
    - *Fixed:* a model's transition whose follow-up the specification declares no
      operation for, an undeclared path or a method the path does not declare, is
      dropped with a `producer_notes[]` entry of kind `unfollowable`, instead of
      probing a route the model made up; a `HEAD` follow-up counts as declared
      wherever the specification declares `GET`.
    - *Fixed:* a drawn header never carries a configured identity's own
      credential, name and value alike; any other value, a state link's included,
      still travels ([ADR-220](../../specforge-engine/adr/findings.md#adr-220)).
    - *Fixed:* a regular expression a producer wrote, in a business rule's
      `matches` or a `pattern` it inferred, decides a text only where its ECMA-262
      and its Python reading agree (`\W` or `\d` on a non-ASCII text, `.` on a
      carriage return are undecided); a declared `pattern` keeps its ECMA reading
      ([ADR-220](../../specforge-engine/adr/findings.md#adr-220)).

- **Report 1.30** — Additive; it ships with protocol `0.2.9`. Adds the
  `grounds.downgraded` values `contradicted_by_seed` and `contradicted_by_bounds`,
  and the `producer_notes[].kind` `contradicted_by_spec`.
- **0.2.7** — A user keeps presets of their own, listed beside the builtins; a run
  says which preset it was one of and the options it used; a history row counts
  the run's unconfirmed defects; and a client can price `generate_contract` with
  `use_llm` before paying for it. **Additive on the wire**: this core serves
  `0.2.0` up to `0.2.7`. It ships with report `1.29`.
    - *Added:* the `presets` family, none of its operations needing a project
      ([Saved presets](presets.md)). `list_presets` answers the builtins in
      `fuzz_options.presets` order, then the saved presets by `name`, each with
      `origin` (`builtin` or `user`), `created_at` and `updated_at` (`null` for a
      builtin), and each run with the `fuzz` parameters a saved run keeps.
      `save_preset` (`name`, `label`, `summary`, `runs`, `replace`) saves one to
      five runs, each refused for every setting `fuzz` refuses before it runs,
      with the same reason, and answers the preset as saved. `delete_preset`
      (`name`, destructive) answers the preset as it was. A core without storage
      lists the builtins alone, and one without the fuzzing stack refuses
      `save_preset` with `DEPENDENCY_UNAVAILABLE`. `fuzz_options.presets` is
      unchanged.
    - *Added:* a saved run stored without a field reads back at its default; a
      saved preset whose runs this core cannot read is listed and deleted by name
      with `runs`, `requires` and `holds_back` empty, never hiding the rest
      ([an unreadable preset](presets.md#unreadable)). `PRESETS_STORE_FAILED` is
      left for a store that cannot be read at all. A saved preset's `holds_back`
      leaves out the holds of a run that keeps `allow_side_effects: true`, which
      lifts them. `save_preset` with `replace: true` overwrites for good: a client
      confirms it like a destructive action.
    - *Added:* the codes `PRESET_NAME_TAKEN` (rpc `-32602`; `data.name`,
      `data.origin`), `PRESET_READ_ONLY` (rpc `-32602`; `data.name`),
      `PRESET_NOT_FOUND` (`data.name`) and `PRESETS_STORE_FAILED`
      (`data.reason`) ([errors](errors.md#presets)).
    - *Added:* `preset` in `fuzz` and `run_pipeline`: `{name, label, origin,
      run_index, run_count}`, which preset the run is one of, checked and kept,
      never interpreted; a malformed one is `INVALID_PARAMS` with
      `data.parameter` such as `preset.run_index`
      ([the `preset` parameter](presets.md#preset-parameter)). A preset's `label`
      and `summary`, and `preset.label`, are one line: a line feed or a carriage
      return anywhere, at the end included, is `INVALID_PARAMS`.
    - *Added:* `analysis.preset` and `analysis.options` in the report document,
      in `get_run`, `get_analysis` and each row of `list_analyses`: the preset
      the run was one of, `null` for none, and the options it used
      ([what a run keeps](presets.md#run-options)). A run stored before reads
      `preset` `null` and `null` where its analysis does not say.
    - *Added:* `remedy` in each entry of `vocabulary.signal_causes`, one sentence
      on the next thing to do about the cause
      ([signal causes](vocabularies.md#signal-causes)).
    - *Added:* `vocabulary.unexercised_details`, `{reason, value, label,
      summary}`: each closed-vocabulary `unexercised.detail` with no list of its
      own, those of `witness_not_found` and `never_judged`, keyed by the pair
      (`reason`, `value`). The details of the other reasons are values of the
      lists named in [what a detail is read from](vocabularies.md#unexercised-detail).
    - *Added:* `recommended` (bool) on every preset of `fuzz_options.presets` and
      of `list_presets`: `true` for `standard` alone
      ([Fuzz options](fuzz-options.md#presets)).
    - *Added:* `capabilities.storage` (bool): `false` for a core with no store,
      which keeps no run, lists the builtin presets alone and refuses
      `save_preset` and `delete_preset` ([capabilities](#capabilities)).
    - *Added:* `run.findings_unconfirmed` in `list_runs` and `get_run`: the run's
      flaky plus unverified defects, refuted ones left out, a defect in both
      states counted once, `null` exactly when `findings_confirmed` is
      ([Run detail](run-detail.md#findings-unconfirmed)).
    - *Added:* `estimate_contract_generation` (family `contract`, `requires`
      project, read-only): the estimate `generate_contract` with `use_llm` asks
      approval for first, with the `approval_token` it accepts, calling no model
      ([Operations](operations.md#estimate-contract-generation)).
    - *Added:* `data.parameter` `load` on the `INVALID_PARAMS` that refuses a
      `load` outside execution mode `performance`, and `runs[N].load` when
      `save_preset` refuses it.
    - *Changed:* `fuzz` and `run_pipeline` refuse every setting the engine
      refuses before anything is produced, each `INVALID_PARAMS` with its reason
      as before and now its `data.parameter`: `examples_per_endpoint` on a runner
      that honors no count, `max_concurrency` and `deadline_ms` below 1, `load`
      for a ladder or a latency limit the engine refuses, and
      `load.concurrency_steps` for a ladder step above the run's own
      `max_concurrency`, which used to fail mid-run with `EXECUTION_FAILED`, after
      its contracts were produced ([settings refused before a run](operations.md#settings-refused)).
    - *Changed:* `generate_contract` without `use_llm` refuses any
      `max_cost_usd` with `INVALID_PARAMS`, as `fuzz` refuses a cap on a producer
      that never pays. `generate_contract` and `estimate_contract_generation`
      refuse a `max_cost_usd` of `0` or less with `INVALID_PARAMS`;
      `generate_contract` used to ask approval for it and then refuse it with
      `CONTRACT_PRODUCER_FAILED`. Both refuse a cap before the route scan starts
      and before any event is sent.
    - *Documented:* `analysis.options` is the analysis's original run's options:
      a replay shows those, not its own `base_url` or `allow_side_effects`, and a
      stored `options.allow_side_effects: true` is not consent. A finding's
      `summary` may hold code spans between backticks and no other markdown, and
      `represented_findings` counts the raw findings one finding stands for
      ([What a finding carries](run-detail.md#finding-text)).

- **Report 1.29** — Additive; it ships with protocol `0.2.7`. Adds
  `analysis.preset` and `analysis.options`.
- **0.2.6** — A finding says where its rule comes from, and one that stands on a
  rule the model only assumed is an LLM suspicion, apart from the defects. A
  seed case is judged against the outcome it expects. What a producer's contract
  gives is sent on top of the strategy's budget and accounted for item by item. A
  `stateful` finding replays alone through its minimal sequence. A run that lacks
  what its mode requires, or that would verify nothing, is refused.
  **Additive on the wire, with semantic changes**: this core serves `0.2.0` up to
  `0.2.6`. It ships with report `1.28`.
    - *Changed:* `fuzz` and `run_pipeline` enforce the `requires` of the variant
      their run takes: a run that lacks one is refused `REQUIREMENT_UNMET`
      (`data.requirement`, `data.parameter`) before its tree is traced or its
      contracts produced. A run that would verify no endpoint is refused
      `NOTHING_VERIFIED` (`data.cause`, `data.endpoints`, and `data.parameter`
      when one lifts it) ([errors](errors.md#execution),
      [ADR-213](../adr/core.md#adr-213)).
    - *Added:* LLM suspicions: a finding that reproduced against a rule only the
      model assumed is kept apart from defects, in the report's `llm_suspicions`,
      counted in `findings_llm_suspicions`, `llm_suspicion` in
      `vocabulary.finding_states`, `kind` `llm_suspicion` in `get_run` and
      `get_finding`, and `state` on the `finding` event. A suspicion never counts
      in `findings_confirmed`, `findings_unique` nor the signal
      ([LLM suspicions](run-detail.md#llm-suspicions),
      [ADR-202](../../specforge-engine/adr/findings.md#adr-202)).
      `findings_llm_suspicions` counts the suspicions after deduplication, as many
      as `llm_suspicions` lists, and the entries of `endpoints` add up to it.
    - *Added:* `covered_by` on every LLM suspicion, in the report and in `get_run`
      and `get_finding`: the confirmed defect of the same run and endpoint that
      already covers it, by the same request or the field both are about, `null`
      when none does; `metrics.findings_llm_suspicions_covered` counts them.
      Derived when read, so a run stored before has them too
      ([covered suspicions](run-detail.md#covered-suspicions),
      [ADR-215](../adr/core.md#adr-215)).
    - *Added:* `grounds` on every defect, suspicion and unconfirmed finding:
      `{basis, quote, downgraded, origin}`, what the rule a finding cites rests on
      and where it is written; `rule_source` on `inspect_finding_source`
      ([grounds](run-detail.md#grounds),
      [ADR-201](../adr/inference.md#adr-201)).
    - *Added:* `grounds.downgraded` `quote_unrelated`: a keyword's quote that was
      found but names neither the keyword's field (in the quote, or in the
      function or spec pointer it was found in) nor its value (a bound within one,
      a count of the pattern, a member, the format) is taken as assumed and noted
      `unverified_quote`. A business rule, an access policy and a seed case are
      never `quote_unrelated` ([ADR-201](../adr/inference.md#adr-201)).
    - *Added:* `grounds_changed` in `compare_runs`' `caveats[].reason`: a finding
      that is a defect in one run and an LLM suspicion in the other is neither
      `possibly_resolved` nor `new` but `inconclusive`, once, in `changes`; no
      other change is degraded ([comparison caveats](vocabularies.md#caveats)).
    - *Changed:* a `stateless` run with `DELETE` endpoints confirms the other
      endpoints' findings before it explores the `DELETE` ones, so a delete no
      longer leaves a real defect `flaky` or `unverified`. Those signatures are
      confirmed while `tick.stage` still says `generating`; `confirming` and
      `signatures_total` cover the `DELETE` endpoints' signatures only
      ([events](events.md#the-event-catalog),
      [ADR-214](../../specforge-engine/adr/runners.md#adr-214)).
    - *Changed:* confirming a finding: a seed case expected to be rejected that
      is rejected is no `contract_completeness` finding; a sibling control
      answered 404 is followed by the endpoint's simplest request; an accepted
      write re-sent and refused as taken rotates a seed case's value under the
      field the refusal names; and one whose resource is gone is re-sent at
      another resource its caller created, the request that reproduced being
      the one reported. Fewer findings end `flaky` or `unverified`, and a
      `minimal_payload` can carry another id than the one first observed
      ([re-sending an accepted write](../../specforge-engine/run-depth.md#accepted-write-resend),
      [ADR-216](../../specforge-engine/adr/findings.md#adr-216)).
    - *Added:* the `standard` preset ("Standard check"), first in
      `fuzz_options.presets`: one `stateless` run with the `default` strategy,
      the same first run as `full` without the call sequences after it
      ([presets](fuzz-options.md)).
    - *Added:* `credentials_refused` in `run.signal_causes` and
      `vocabulary.signal_causes`, and `requests_refused` on each entry of
      `endpoints`, in the report and in `get_run`: a run whose targeted endpoint
      answered every response with `401` or `403`, as when the target no longer
      accepts the identities' tokens, reads `degraded` instead of `clean`. An
      `auth` run never raises it; a run stored before reads `requests_refused`
      `null` and never raises it
      ([signal causes](vocabularies.md#signal-causes),
      [refused requests](run-detail.md#requests-refused),
      [ADR-217](../adr/core.md#adr-217)).
    - *Added:* a finding's `request` says where its payload came from: `origin`
      (`drawn`, `witness` or `seeded`), `seed_case_id` and
      `seed_case_description`.
    - *Added:* `observed_payload` and `observed_headers` on every unconfirmed
      finding, in the report and in `get_run` and `get_finding`: the payload, by
      zone, and the headers the first request of its group sent, redacted as a
      crash's reproducer is; both `null` for a finding stored before
      ([the observed request](run-detail.md#observed-request)).
    - *Added:* invariants `expected_rejection` and `expected_acceptance`, and the
      `oracle_need` `seed_case_expectation`
      ([ADR-203](../../specforge-engine/adr/findings.md#adr-203)).
    - *Added:* `extra` and `extra_run` in each phase of `budget_by_phase`, and
      `adds_contract_extra` on every variant of `fuzz_options`: what a producer's
      contract adds on top of `examples_per_endpoint`
      ([budget per phase](run-detail.md#budget-by-phase),
      [ADR-204](../../specforge-engine/adr/measurement.md#adr-204)).
    - *Added:* `contract_usage` on each endpoint and `metrics.contract_items`:
      every item a producer's contract gave and what the run did with it, with
      `vocabulary.contract_item_kinds`, `unexercised_reasons` and
      `unjudged_reasons` ([the contract's account](run-detail.md#contract-usage)).
    - *Added:* `requests_shrink` per endpoint, `consumer_values` and
      `metrics.stateful_chains`; `link_producer_missing`, `link_chain_cyclic`,
      `link_producer_cut_off` and `link_value_other_identity` in
      `unprobed_reason`, and `link_value_never_produced` now means the
      endpoint's producers were sent before it and returned nothing it could use
      ([unprobed reasons](vocabularies.md#unprobed-reason)).
    - *Added:* `producer_notes` and `vocabulary.producer_note_kinds`, `run.producer`,
      `recurring_findings`, and `details` on every warning and on a report's
      `error` ([run detail](run-detail.md#producer-notes)).
    - *Changed:* `replay_finding`, and so `verify_finding_fix`, replays a confirmed
      `stateful` finding stored from this version on through its minimal sequence;
      its answer adds `steps` and `failed_step`, and `inconclusive_reason` gains
      `state_not_rebuilt` ([finding replay](finding-replay.md#stateful),
      [ADR-207](../../specforge-engine/adr/runners.md#adr-207)).
    - *Added:* `llm_suspicion_changes` and the caveat `contract_extra_differs` in
      `compare_runs` ([comparison caveats](vocabularies.md#caveats)).
    - *Added:* `holds_back` on every mode and preset, `clears` on every producer
      row, `fuzz_options.holds_lifted_by` and `asks_for` on every preset run
      ([fuzz options](fuzz-options.md#the-object)).
    - *Added:* `observation.marker` values `partly_enforced_rule`,
      `unenforced_inferred_rule`, `slow_only_under_load` and `echo_overwritten`;
      `control.source` `not_tried`; `control.latency_samples_ms` on every control,
      and a `control` on a `latency_sla` finding
      ([ADR-210](../../specforge-engine/adr/findings.md#adr-210),
      [ADR-211](../../specforge-engine/adr/findings.md#adr-211),
      [ADR-208](../../specforge-engine/adr/runners.md#adr-208)).
    - *Changed:* mass-assignment keys are injected into, and judged under, an
      object that admits extra keys but declares properties of its own
      ([ADR-209](../../specforge-engine/adr/compiler.md#adr-209)); a
      `latency_sla` finding shows the payload slow most often.
    - *Changed:* `estimate_inference` expects a contract answer of 1880 output
      tokens for `qa` and 2115 for `security`, so its `output_tokens`,
      `cost_usd` and `run.inference_cost.estimated` are higher for the same
      work; a model whose answer fails validation is asked again once, not
      twice, so `worst_case_cost_usd` counts two answers per model, not three. Contracts cached by an earlier
      version are not reused: the prompt changed, and it is part of the cache key.
    - *Changed:* the `stateful` mode's summary says what the run sends: sequences
      of about 10 calls until it has sent a floor of requests that grows with the
      examples asked for and the endpoints, then until 4 passes in a row find
      nothing new ([ADR-206](../../specforge-engine/adr/runners.md#adr-206)).
      `performance`'s `ladder` no longer lists `rule_witness`: each step sends
      the strategy's `valid` traffic alone.

- **Report 1.28** — Additive; it ships with protocol `0.2.6`. Adds
  `llm_suspicions`, `producer_notes`, `recurring_findings` and `run.producer`;
  `grounds` and the request's `origin`, `seed_case_id` and
  `seed_case_description` on every finding; `covered_by` on every LLM
  suspicion; `findings_llm_suspicions`, `findings_llm_suspicions_covered`,
  `stateful_chains` and `contract_items` in `metrics`; `requests_shrink`,
  `consumer_values`, `contract_usage`, `findings_llm_suspicions` and
  `requests_refused` on each endpoint; the signal cause `credentials_refused`;
  `extra` and `extra_run` in each phase of `budget_by_phase`;
  `latency_samples_ms` on a `control`; `observed_payload` and `observed_headers`
  on every unconfirmed finding; and `details` on the envelope's `error`.
  `planned` is the strategy's share alone, and `examples_planned` sums `planned`
  and `extra`.
- **0.2.5** — A finding's category and severity read like the other terms, with a
  label and a summary; a capped run says which model has no price before it is
  sent; a capped `generate_contract` holds every call it sends within its cap; and
  `auth` says it needs the access policies a producer declares, with each producer
  saying whether it meets that.
  **Changes the shape of two fields, kept for older clients**: this core serves
  `0.2.0` up to `0.2.5`. It ships with report `1.27`, as `0.2.4` did.
    - *Changed:* `vocabulary.categories` and `vocabulary.severities`, in `hello`
      and `describe`, list each term as `{value, label, summary}`, in the same
      order as before: a category in the engine's declaration order, a severity
      from the most severe ([category](vocabularies.md#category),
      [severity](vocabularies.md#severity)). A client that asked `hello` for a
      version before `0.2.5` still gets plain strings in both.
    - *Changed:* a variant's `requires` is read off the engine's runners, and
      `auth`'s is `["identities", "access_policies"]`. `access_policies` is a new
      value: the endpoints' access policies a producer's contracts declare,
      without which an `auth` run sends nothing. A variant's `invariants` are what
      it reports once its `requires` are met
      ([which variant a run gets](fuzz-options.md#which-variant)). `requires` is
      an open list, so a client of any version gets the new value.
    - *Changed:* a preset's `requires` is what the variant each of its runs takes
      requires, where it was what any variant of the run's mode required;
      `access-check`'s is `["identities", "access_policies"]`.
    - *Added:* `meets` in each row of `fuzz_options.producer_supplies`: the values
      of a variant's `requires` the producer's contracts can meet,
      `["access_policies"]` for `fixture` and `inference` and `[]` for `none`, so a
      client tells a requirement met without a table of its own
      ([the object](fuzz-options.md#the-object)).
    - *Changed:* a capped `fuzz`, `run_pipeline` or `generate_contract` refused
      because a model of its chain has no price is still `INVALID_PARAMS`, now
      with `data.parameter` naming the cap it was given, `producer.max_cost_usd`
      or, for `generate_contract`, `max_cost_usd`, and `data.model`, the model
      with no price ([errors](errors.md#producer-invalid-params)).
    - *Fixed:* a capped `generate_contract` with `use_llm` whose chain has a model
      with no price is refused before its route discovery is sent, rather than
      after paying for the discovery and writing the contract.
    - *Fixed:* a capped `generate_contract` with `use_llm` holds every call it
      sends against `max_cost_usd`: its two route discovery calls and its response
      calls besides the contract inferences, so a discovery that alone passes the
      cap is no longer sent. Each call is held at its estimated worst case, the
      input as sent and the output at the expected answer length. A discovery the
      cap cannot hold is refused `CONTRACT_PRODUCER_FAILED` before its next call,
      with nothing written; a response call it cannot hold is not sent, and its
      endpoint's `refinement_error` says so. A discovery one call paid for is kept
      for the next call, which does not pay for it again, even when the first was
      refused after it ([its cap](operations.md#generate-contract-cap)).
    - *Added:* `unpriced_models` (list of strings) in `estimate_inference`, and so
      in the `data.estimate` of `INFERENCE_APPROVAL_REQUIRED`: the models, primary
      or fallback, a pending inference's worst case has no price on; empty when
      every model is priced. It names the model a capped run would be refused for
      before the run is sent ([the estimate](operations.md#estimate-inference)).

- **0.2.4** — The run picker reads its words and facts from the core: what each
  mode, variant, strategy, phase and preset is, what a run can find and what
  selects a variant. An endpoint says whether it needs a login, and a finding's
  explanation and fix see where its route is registered. A run's ticks say when it
  is confirming its findings, and a base URL that names any declared server is
  sent as given. **Additive on the wire,
  with semantic changes**: this core serves `0.2.0` up to `0.2.4`. It ships with
  report `1.27`, as `0.2.3` did.
    - *Added:* `label` and `summary` on every mode, variant, strategy and preset of
      `fuzz_options`, and two lists: `fuzz_options.phases` (`{value, label,
      summary}`) and `fuzz_options.changes` (`{value, label}`). `auth` reads
      *Authorization* ([labels and summaries](fuzz-options.md#labels-and-summaries)).
      A mode's `summary` says what it sends, never what a finding means (the
      invariant's `summary`) nor what it needs (its variants' `requires`).
    - *Added:* `vocabulary.attack_families`, each attack family as `{value, label,
      summary}` ([attack families](vocabularies.md#attack-family)). `injection` and
      `sql_injection` send the same payloads, and their summaries say so alike.
    - *Added:* `vocabulary.invariants[].summary`, a sentence for a person on what a
      finding of the invariant means, for every invariant; never `null`.
      `description` keeps carrying an `intrinsic` invariant's rule, `null` for a
      `declared` one.
    - *Added:* `vocabulary.signal_causes`, each `run.signal_causes` value as
      `{value, label}`, in the order they render
      ([signal causes](vocabularies.md#signal-causes)). The core's own, like
      `exclusion_dispositions`.
    - *Added:* what a run can find: `invariants` and `invariants_when` on every
      variant, `supplies` on every strategy, `fuzz_options.producer_supplies`,
      `fuzz_options.request_supplies` and `vocabulary.oracle_needs`
      ([what a run can find](fuzz-options.md#what-a-run-can-find),
      [ADR-199](../../specforge-engine/adr/strategies.md#adr-199)). An invariant
      more than one need lets a variant report, such as `input_validation` through
      a strategy's `out_of_schema_field` or a producer's `rule_witness`, sits in a
      row for each.
    - *Added:* how a run gets a variant: `selected_by` (`null`, or `{parameter,
      when}`), `requires` and `examples_cap` on every variant; `omits_read_only` and
      `promotes_attack_hints` on every strategy; and
      `fuzz_options.limits.max_concurrency_default`, the default of the core's
      `engine.max_concurrency` option, which a project's config can change
      ([which variant a run gets](fuzz-options.md#which-variant)).
    - *Added:* four presets, `stateful-flows`, `resilience-check`, `access-check`
      and `stress-ladder`; `load` and `variant` on every preset run, and `requires`
      on every preset ([presets](fuzz-options.md#presets)). A client of `0.2.0` up
      to `0.2.3` is not offered a preset with a run that carries `load` or
      `variant`, today `stress-ladder`, which it would run as plain `flat` load.
    - *Added:* a `help` for every parameter of `fuzz`, `run_pipeline`'s run
      parameters and `estimate_inference`, nested fields included. *Changed:* the
      `help` of `examples_per_endpoint` and `allow_side_effects` says what they do:
      what the count means for a `stateful` run, and everything the safety guard
      holds back, a declared transition to an endpoint outside the run included.
      *Changed:* every parameter's `help` is one line.
    - *Added:* `requires_auth` (`true`, `false` or `null`) on each row of
      `list_endpoints` and on `get_endpoint`; the schema types both results
      ([which endpoints need a login](operations.md#requires-auth)).
    - *Changed:* `explain_finding` (with `include_code`) and `propose_fix` also send
      the model the lines where the code registers the finding's route; their
      estimates price the longer prompt, and a finding whose registration is now
      shown is explained and fixed again once
      ([the code the model sees](replay-and-fixes.md#code-shown)). The route is
      looked for under the server path the finding's request URL went to, else
      under each server the contract declares; matches under more than one show
      none.
    - *Fixed:* a `base_url` that already ends in a server path the contract
      declares, any of its `servers`, is sent as given: `http://h/v2` against
      servers `/v1` and `/v2` went to `http://h/v2/v1`. A `stateful` follow-up
      written with any declared server path in front loses it, the longest first
      ([the target base URL](operations.md#base-url)).
    - *Added:* `stage` (`generating` or `confirming`) in a `stateless` or
      `performance` run's `tick`, with `signatures_done` and `signatures_total`
      while it is `confirming`, the stretch where the run re-sends each distinct
      finding to confirm and shrink it. A tick that changes `stage` is sent
      whatever the rate limit, so `tick` is at most ten per second plus one at
      each stage change ([events](events.md#the-event-catalog)).

- **0.2.3** — An inference failure is never a quiet `clean`: the cost cap holds
  each inference's worst case, an endpoint nobody judged a write is held under
  load, and a `stateful` run's ticks say how far it went. **Additive on the
  wire**: this core serves `0.2.0` up to `0.2.3`. It ships with report `1.27`.
    - *Added:* `contracts_unproduced` in `run.signal_causes`: one or more
      endpoints of the run are in `producer_exclusions`
      ([signal causes](vocabularies.md#signal-causes)).
    - *Added:* `worst_case_cost_usd` in `estimate_inference` and in the
      `data.estimate` of `INFERENCE_APPROVAL_REQUIRED`: every re-ask and fallback
      model included, `null` when unpriced
      ([the estimate](operations.md#estimate-inference)).
    - *Changed:* `producer.max_cost_usd` holds each inference's worst case when it
      is admitted, and `exceeds_cap` judges `worst_case_cost_usd`; so does the
      estimate `generate_contract` asks approval for. A capped `fuzz` or
      `run_pipeline` whose worst case has no price is refused `INVALID_PARAMS`
      naming the unpriced model, before any inference.
    - *Changed:* a contract inference's expected `output_tokens` are measured per
      profile, and higher for the `security` and `exposure` strategies.
    - *Changed:* the safety guard holds as `assumed_write` an endpoint whose method
      is not safe and whose risk no producer declared, or that leaves
      `write_operation` out, in `performance`, `resilience` and a custom mode,
      unless `allow_side_effects`. `assumed_write` is a new value of
      `vocabulary.hold_reasons` and of `held_back_by`
      ([ADR-196](../../specforge-engine/adr/engine.md#adr-196)).
    - *Changed:* the `inference` prompt asks for the rules that tie two input
      fields, a field to a literal, or that a description declares, and reads the
      operation's `summary` and `description`. Every cached inferred contract is
      inferred again once, on its endpoint's next run.
    - *Added:* `passes` and `max_passes` in a `stateful` run's `tick`.
      *Fixed:* its `findings` rises with each `finding`
      ([events](events.md#the-event-catalog)).
    - *Fixed:* an Anthropic model's contract answered inside a fenced block is
      read. An unparsable answer is re-asked up to twice on each model, each time
      within what is left of the call's time; a provider failure after a re-ask
      moves on to the next model.
    - *Changed:* a `producer.source_repo` that is not a directory answers
      `CONTRACT_PRODUCER_FAILED` (`data.source`, `data.detail`); a missing one is
      still `INVALID_PARAMS`, now with `data.parameter`
      ([errors](errors.md#producer-invalid-params)).

- **Report 1.27** — Additive; it ships with protocol `0.2.3`, `0.2.4` and `0.2.5`. Adds
  `contracts_unproduced` to `run.signal_causes`.

- **0.2.2** — A run's detail counts its unconfirmed defects once, says in which
  phase an identity got no examples, keeps a replay's verdicts, and says ahead
  whether a finding can be replayed alone. **Additive on the wire**: this core
  serves `0.2.0` up to `0.2.2`. It ships with report `1.26`.
    - *Added:* `metrics.unconfirmed_unique` in `get_run` (`total`, `flaky`,
      `unverified`, `refuted`): the run's unconfirmed defects, each counted once by
      the identity `compare_runs` pairs defects by, leaving out a defect the run
      also confirmed. `findings_flaky`, `findings_unverified` and
      `findings_refuted` count occurrences ([The finding counters](run-detail.md#metrics)).
    - *Added:* `starved` in each phase of an endpoint's `budget_by_phase`, in
      `get_run` and the report document; a phase planned with zero examples is
      listed when the run declares identities. `starved_identities` is the union
      over the phases ([Budget per phase](run-detail.md#budget-by-phase)).
    - *Changed:* an analysis's replay rules a recorded request `possibly_resolved`
      only behind a witness, an earlier recorded success of the same identity that
      answered as recorded, and never when the replay now refuses its credentials
      (`401` or `403`). The defect recorded there is `inconclusive` with it, in
      `replay`'s `verdicts`, `defect_verdicts` and `judged`, and in `compare_runs`
      against that replay. A replay stored before keeps its verdicts
      ([Replay verdicts](vocabularies.md#replay-verdicts)).
    - *Added:* `finding_id` on each entry of a replay's `defect_verdicts`, in the
      `replay` answer, the report document and `get_run`. `judged.recorded_defects`
      counts the recorded run's confirmed findings, one per phase.
    - *Added:* `replay` in `get_run` (`judged` and `defect_verdicts`, `null` for a
      run that is no replay, for a replay stored before and for one whose stored
      verdicts are incomplete), and `run.judged` in
      `list_runs` and `get_run` ([A stored replay's verdicts](run-detail.md#replay)).
    - *Changed:* `compare_runs` against a replay reads its verdicts from the store:
      pruning its report no longer leaves every defect `inconclusive`. A replay
      stored before still reads its report and can still raise a
      `replay_report_*` caveat.
    - *Added:* `replay_alone` (`possible`, [`reason`](vocabularies.md#replay-alone-reason):
      `stateful`, `refuted`, `trace_pruned` or `not_in_trace`) on every finding, in
      `get_run` and `get_finding`. Every finding of a `stateful` analysis is
      `stateful`. It is `null` when not known ahead: stored before, or by a core
      whose trace matcher had another version. It covers neither consent nor the
      live credentials ([Replaying a finding alone](run-detail.md#replay-alone)).
    - *Added:* `data.reason` in `REPLAY_NOT_REPRODUCIBLE` when a finding is refused
      for one of `replay_alone`'s reasons; every other cause carries none.
    - *Changed:* storing a run reads its trace back from the bytes it stores: a
      trace that does not read back now fails storing the run, instead of every
      later replay of it.
    - *Changed:* `replay_finding` and `verify_finding_fix` look for the finding's
      request in the trace before they ask for consent: a finding whose request is
      not there is `REPLAY_NOT_REPRODUCIBLE` where it was
      `SIDE_EFFECTS_CONSENT_REQUIRED`.
    - *Added:* `reasons` in `SIDE_EFFECTS_CONSENT_REQUIRED`'s `data`: every case
      that applies, `safety_breached` before `recorded_with_side_effects`; `reason`
      is the first of them, so a recording made with `allow_side_effects` that
      also breached the guard reads `safety_breached` where it read
      `recorded_with_side_effects` ([Replay consent](operations.md#replay-consent)).
    - *Fixed:* an endpoint with a finding that only a shrink reached, as a
      `stateful` shrink can, counts as exercised: it is in `coverage.exercised` and
      the scope `compare_runs` rules by, and no longer in `endpoints_unreached`. Its
      `requests` still count exploration only.
    - *Added:* [`link_value_never_produced`](vocabularies.md#unprobed-reason) and
      `rule_never_drawn` in `unprobed_reason` and `vocabulary.unprobed_reasons`:
      why a `stateful` run that was not cut short never sent a targeted endpoint;
      with them, the signal cause `stateful_endpoints_unsent`, named after both,
      and those endpoints leave `endpoints_unreached`. `rule_never_drawn` also
      covers a rule whose arguments could never be drawn.
    - *Changed:* `estimate_finding_explanation`, `explain_finding`,
      `estimate_finding_fix` and `propose_fix` take a finding in any state, and the
      model is told what its `state` means. `propose_fix` may answer a `refuted`
      finding with an empty fix; `apply_finding_fix` refuses it with
      `FIX_EMPTY_OR_UNAPPLICABLE`. The state, and the control the finding was
      judged by (whether it had one, its source, whether it failed), are part of
      the explanation's and the fix's cache key ([Explaining and fixing an unconfirmed finding](replay-and-fixes.md#unconfirmed)).
    - *Changed:* why static analysis could not resolve an endpoint is an English
      sentence the core writes for its `code`, in `endpoint_failed`,
      `analyze_endpoints`' `failures`, `ENDPOINT_ANALYSIS_FAILED`,
      `STATIC_ANALYSIS_REQUIRED` and `estimate_inference`'s `untraced`. The `code`
      is unchanged ([the sentences](errors.md#analysis-failure-reasons)).

- **Report 1.26** — Additive; it ships with protocol `0.2.2`. Adds `starved` to
  each phase of `endpoints[].budget_by_phase`, and `finding_id` to each entry of
  `replay.defect_verdicts`; a report written before `1.26` has none.

- **0.2.1** — A finding's replay says what it judged and why it could not tell,
  and earns `possibly_resolved` behind witnesses. **Additive on the wire**: this
  core serves `0.2.0` up to `0.2.1`. The report stays `schema_version` 1.25.
    - *Added:* on `replay_finding`'s answer, and so on `verify_finding_fix`'s
      `replay`: `judged` (`oracle_scope`, `requests_sent`, `controls_resent`;
      `null` for a cancelled replay), [`inconclusive_reason`](vocabularies.md#inconclusive-reason)
      (`no_answer`, `stale_target`, `credentials_refused`, `witness_diverged`,
      `unwitnessed`, `not_observable_without_contract`), `witnesses` (the recorded
      reads sent before the finding's request) and `exchange` (the finding's
      request and its answer this time, in `get_finding`'s evidence shape)
      ([Finding replay verdicts](finding-replay.md)).
    - *Changed:* a finding's replay is `possibly_resolved` only when the server
      answered, runs the code with the fix, its credentials pass or are proven, and
      witnesses answered as recorded; otherwise it is `inconclusive` with the first
      reason that holds, and resolves nothing. An `inconclusive` replay takes an
      earlier `resolution` away. `present` is unchanged
      ([how the verdict is reached](finding-replay.md#verdict)).
    - *Changed:* when no witness answers, the finding's request is not sent
      (`no_answer`, `exchange` `null`, the server's log not read). `fidelity` is
      `reduced` when a witness diverged, the server's log is then not kept, and
      `run_status` is the worse of the witnesses' run and the finding's.
    - *Changed:* a `401` or `403` to a request recorded with credentials, where the
      recording got neither, never meets `acceptance` while no witness proves the
      credentials ([credentials](finding-replay.md#credentials)).
    - *Changed:* `fix_applied_at`, `stale_reason` and `stale_target`, in
      `replay_finding` and in `inspect_service` with `finding_id`, speak of the
      newest fix applied over the finding's handler files, its own or another
      finding's ([stale builds](finding-replay.md#stale)).
    - *Added:* [`scope_differs`](vocabularies.md#caveats) in `compare_runs`'
      `caveats[].reason`, side `pair`.
    - *Fixed:* `compare_runs` between a run of one endpoint and a run of many no
      longer rules the others' defects `possibly_resolved`: a defect the `after`
      run lacks, on an endpoint it did not exercise, is `inconclusive`.
    - *Changed:* `compare_runs`' `comparable` is ruled after every caveat, the
      `replay` one included: a comparison against a replay is never `comparable`.

- **0.2.0** — The compatibility kept for `0.1.x` clients goes away, and a cut no
  endpoint caused names none. **Breaking: this core serves `0.2.0` only**; a
  client asking for any `0.1.x` gets `PROTOCOL_VERSION_MISMATCH` with `oldest`
  `0.2.0` ([ADR-189](../adr/protocol.md#adr-189)). The report is `schema_version`
  1.25.
    - *Removed:* `stack_trace` on the findings of `get_run` and `get_finding`;
      `hacker` as a `strategy` value of `fuzz`, `run_pipeline` and
      `estimate_inference` (refused `INVALID_PARAMS` like any unknown strategy:
      send `security`); `strategy_mode` from `list_analyses`, `get_analysis`,
      `get_run`'s `analysis` and the report document's `analysis` (read
      `strategy`).
    - *Changed:* `run.truncation.endpoint_id` is `null` with reason
      [`flaky_generation`](vocabularies.md#truncation-reason), and the
      `truncated` event carries no `endpoint` for it; every other reason names
      one.
    - *Added:* [`run_truncated`](vocabularies.md#signal-causes) in
      `run.signal_causes`: a `truncated` run is always `degraded`, and a `fuzz`
      reply carries the `degraded_signal` warning naming it. The operation's
      `status` stays `completed` for such a run.
    - *Added:* [`requests_unanswered`](vocabularies.md#signal-causes) in
      `run.signal_causes`: an endpoint that leaves at least three of its
      requests, and at least 5 % of them, with a timeout or an availability
      failure makes the run `degraded`.
    - *Added:* `observation.marker` `inferred_rule_database_error`: a rejection
      of a value only an inferred rule forbids, whose body shows a database
      error, does not show the server applies the rule
      ([Witnesses](../../specforge-engine/witnesses.md#what-it-reports)).
    - *Changed:* a `stateful` run stops after two consecutive passes without
      progress, sends inferred-rule witnesses among its draws, and gives one
      further pass to the targeted endpoints it never reached and what produces
      their values ([Run depth](../../specforge-engine/stateful-depth.md#stateful-depth)).
    - *Changed:* a `control`'s `known_answer` is sent on every method, and on a
      write it follows a resource the accepted `attribution` renamed; a
      whole-request rejection that reproduces is `unverified` when a value in
      question was already accepted at its field
      ([Control requests](../../specforge-engine/control-requests.md)).
    - *Changed:* in a `performance` run, a latency finding and a crash are
      reported as observed, and every finding judged against the contract is
      shrunk and judged like a stateless one; in an `auth` run, an
      `access_control` finding and a crash are confirmed, and every finding judged
      against the contract is `unverified`
      ([Findings](../../specforge-engine/findings.md#states)).
    - *Changed:* the engine's warnings, not only its errors, are written to the
      core's stderr.

- **Report 1.25** — Breaking; it ships with protocol `0.2.0`. `analysis.strategy_mode`
  is removed (`analysis.strategy` stays). `run.truncation.endpoint_id` is `null`
  with reason `flaky_generation`. `run.signal_causes` gains `run_truncated` and
  `requests_unanswered`; `observation.marker` gains `inferred_rule_database_error`.
  The HTML report's header shows `Strategy`, the canonical value.

- **0.1.30** — A finding says what resolves it: `resolution` (`fix_id`,
  `fix_finding_id`, `replayed_at`) on every finding and on `replay_finding`'s
  answer, and `covering_fixes` on `inspect_finding_source`. The truncation reason
  `flaky_generation` is new: a stateful run whose passes kept ending because the
  target answered differently from an earlier test case ends `truncated`.

- **0.1.29** — An applied fix is verified with one build and a replay in a single
  operation, `verify_finding_fix`; `check_finding_fix` and `apply_finding_fix`'s
  `check` are removed, a proposed fix carries `build_failure`, and `propose_fix`
  takes `mend_build`. `set_finding_trace` keeps text with no stack frame as notes.

- **0.1.28** — `check_finding_fix` runs an applied fix's build apart from applying
  it, `inspect_finding_source` answers `server_trace`, and an edit quoted with the
  prompt's line numbers holds.

- **0.1.27** — An applied fix is checked with the project's own build and taken
  out again when it breaks it. `inspect_finding_source` and `set_finding_trace` are
  new; the config gains `replay.log_file` and the `fix` group
  (`fix.check_command`, `fix.check_timeout_s`).

- **0.1.26** — A replay finds the API under test on its port (`inspect_service`),
  can build and start it again first (`replay_finding`'s `rebuild`, error
  `REBUILD_FAILED`), and says when it still runs the code from before the
  finding's applied fix (`stale_reason`). The config gains
  `replay.rebuild_command`, `replay.hot_reload`, `replay.rebuild_timeout_s` and
  `replay.ready_timeout_s`.

- **0.1.25** — A replay says when the server still runs the code from before a finding's
  fix, a fix is aimed at where the server crashed, and a finding on a rule only a produced
  contract declares is judged by a plain request. Additive on the wire, with semantic
  changes; the report is `schema_version` 1.24. `replay_finding` answers `stale_target`,
  `null` unless the server logged a trace the applied fix cannot have logged.
  `revert_finding_fix` undoes an applied fix, and `status` gains `reverted`.
  `estimate_finding_explanation` and `estimate_finding_fix` take `include_prompt` and
  answer `prompt`. Entries of a fix's `discarded` carry `search`. The truncation reason
  `pass_limit_reached` is new. Explanations and fixes name the places that call the
  crashing function, a fix can add the import it needs, and a finding recorded as a crash
  with no stack trace is replayed once alone first when `replay.log_container` is set. A
  2xx to a value breaking a declared constraint gets an `acceptance` too. The
  `input_validation` and whole-request `contract_completeness` controls change: see
  [Control requests](../../specforge-engine/control-requests.md). A `replay_finding` of a
  `refuted` finding fails with `REPLAY_NOT_REPRODUCIBLE`.

- **Report 1.24** — A `control` carries the further requests that judged it.
  Additive; it ships with protocol `0.1.25`. A `control` can carry `attribution`,
  `peer`, `occupancy` and `known_answer`, and always carries `source`. See
  [What the report shows](../../specforge-engine/control-requests.md#evidence).

- **0.1.24** — A finding and a focus entry name a nested body field by its path,
  `input_validation` judges patterns and formats, and a finding whose control
  could not judge it is left unverified. Additive on the wire, with semantic
  changes; the report stays `schema_version` 1.23. `unprobed_reasons` gains
  `link_target_reserved`: an `auth` or `resilience` run sends nothing at an
  endpoint whose state link writes a bound value into a header the credentials or
  the transport own, counted under `access_preconditions_unmet`; an `auth` run
  whose only endpoint with a policy to cross is left unprobed this way fails with
  `EXECUTION_FAILED`. A finding's `request.poisoned_field` names a field inside a
  body object or array element by its dotted path (`user.email`, `items.0.price`,
  `0.role` for a body sent as an array), and so do the `rule_id`s of
  `input_validation`, `information_disclosure`, `reflected_payload`,
  `input_induced_timeout` and `mass_assignment` (`body.user.email`): the
  signatures of findings on nested fields change, those on top-level fields do
  not. A produced contract's `attack.focus_fields` and `sensitive_fields` name a
  nested field by the same path (`body.article.title` reaches that leaf only,
  `body.items.0.price` the field in every element, `body.0.price` or
  `body.$.0.price` a field of a body sent as an array); a `focus_fields` entry is
  checked along its whole path, and one the endpoint does not declare there makes
  the contract unusable (with the `inference` producer the endpoint falls back to
  `schema_only`, with the `fixture` producer the run stops). The `inference`
  prompt teaches those paths, so every cached inferred contract is inferred again
  once. `input_validation` judges a declared `pattern` and `format` (its
  `expected` carries the key `pattern` or `format`), reads a text as a lenient
  server does (`"+4"` for an integer is `4`; `"1"` or `"yes"` for a boolean is
  not a proven violation), and cites the text sent. A `mutation` finding names a
  judged field only when the mutation provably breaks that field's contract. A
  finding whose control request got an answer that cannot judge it (the server
  rejected it, or a `mass_assignment` control's success holds no object) is
  `unverified`, not `confirmed`. Path and header values are sent in
  OpenAPI's `simple` style, each part spelled as in the query (`true`, arrays
  joined by commas, objects as `k1,v1,k2,v2`); a `null`, empty-array or
  empty-object path value is not sent, and the bytes on the wire change.
  Mass-assignment keys are also injected inside the body's objects, the elements of
  a body sent as an array included, never under an object that admits extra keys;
  a form or multipart echo is compared with the key's value as sent.
  `contract_completeness` checks a `format` with the JSON Schema 2020-12 checker
  and reads a `pattern` as ECMA-262. A string with a known `format` is drawn
  within its declared length; an endpoint is excluded only when no valid text of
  the format fits ([Field addressing](../../specforge-engine/field-addressing.md),
  [Proving a violation](../../specforge-engine/provable-violation.md),
  [ADR-173](../../specforge-engine/adr/models.md#adr-173) to
  [ADR-185](../../specforge-engine/adr/engine.md#adr-185)).

- **0.1.23** — A finding a control request refuted is listed with that control, a
  `resilience` server error is confirmed by resending its attack, and the runs go
  deeper. Additive on the wire, with semantic changes. `finding_states` gains
  `refuted`: a finding a control request showed is not a defect, listed in
  `unconfirmed_findings` with its `control`. A stateless `contract_completeness`
  finding whose rule is `request` can be refuted: the same request with fresh
  string values was accepted once and rejected the same way when sent again, a
  conflict with stored state; its `control` is the accepted request.
  `unprobed_reasons` gains `owner_identity_missing`: a `resilience` run with no
  valid identity sends an `owner_only` endpoint nothing, counted under
  `access_preconditions_unmet`. `resilience` builds its attacks on the endpoint's
  minimal valid request, on a resource provisioned for the owner of an
  `owner_only` endpoint; its variant's `phases` is `["valid"]`, and `security` and
  `exposure` gain `payloads` in its `effects` rows (and `field_hints` with the
  `fixture` or `inference` producer). A `resilience` server error is resent twice:
  one that does not come back on both resends is `flaky`; a confirmed one carries
  the clean base request sent afterwards as its `control`, and its `summary` says
  whether the attack left the endpoint broken. A `stateful` run continues past its
  first defect, until a pass finds nothing new or 25 distinct defects, or 25
  distinct flaky ones, are found; its defects carry `request.trigger_fields`, and
  two defects with one signature but different trigger fields are reported apart.
  A `DELETE` removes the resource it consumes from what later steps draw, and a
  deleted-resource transition is derived when the resource's read declares 404 or
  410, only where the deleting path has a single placeholder, its last segment; a
  transition whose follow-up path has a placeholder its probe does not fill is
  rejected and listed in `excluded_endpoints`. A `stateless` run sends producers
  first and deletes last, and draws path identifiers mostly, and query values
  sometimes, from what the run's successful responses returned; a request whose
  method is not safe draws only values the run created, unless the run allows side
  effects (`allow_side_effects`), when it may also reuse values it only read; a
  value a finding holds is never reused by such a request. In `valid`, a string named
  like an email, a username or a password gets a usable value when its contract
  constrains it in no other way. An object parameter's examples seed its
  properties ([Run depth](../../specforge-engine/run-depth.md),
  [ADR-162](../../specforge-engine/adr/runners.md#adr-162) to
  [ADR-172](../../specforge-engine/adr/measurement.md#adr-172)).

- **Report 1.23** — A finding a control request refuted is listed, with the
  control that refuted it. Additive; it ships with protocol `0.1.23`. An entry of
  `unconfirmed_findings` can carry `state` `refuted`, with its `control` and a
  `summary` that says it was refuted. See the
  [Run Report](../../../user-guide/reports.md#unconfirmed-findings).

- **0.1.22** — A replayed crash says whether it now answers as its fix was asked
  to, and explanations and fixes start from what the fuzzer measured. Additive on
  the wire, with semantic changes. `replay_finding` answers `acceptance` for a
  finding recorded as a crash: the 4xx statuses the contract declares for the
  operation, the status observed, and whether it `met` one of them. `explain_finding`
  and `propose_fix` send the model the facts the fuzzer measured, and `propose_fix`
  applies a fix whole or not at all, asking once more when an edit is refused.

- **0.1.21** — A finding's request can be re-sent alone to check a fix, and the
  stack trace its server logged meanwhile is kept and reaches the explanation and
  the fix. Additive. `replay_finding` sends the one recorded request a finding was
  reported from, under its analysis's recipe, and rules it `present`,
  `possibly_resolved` or `inconclusive`. The option `replay.log_container` names the
  Docker container the API runs in, whose log is read for the stack trace while
  the request is in flight.

- **0.1.20** — A run picks one of five strategies by its canonical name and how
  many examples it asks of each endpoint, and the handshake says what each mode,
  strategy and producer changes. Additive on the wire, with semantic changes.
  `strategy` on `fuzz`, `run_pipeline` and `estimate_inference` takes `default`,
  `security`, `conformance`, `smoke` or `exposure`; `hacker` is still accepted as
  `security`, never listed and never sent back, and the `started` event carries
  the canonical value. An analysis carries `strategy` beside `strategy_mode`, its
  label for older clients. `examples_per_endpoint` on `fuzz` and `run_pipeline`, at least 1;
  a smaller one, or one asked of a runner that honors no count (the `performance`
  ladder, `auth`, `resilience`), is refused `INVALID_PARAMS`. `hello` and
  `describe` carry [`fuzz_options`](fuzz-options.md); the schema now requires
  `vocabulary` and `fuzz_options` in `hello`. The opt-in invariant
  `undeclared_response_field` (`contract_hygiene`, `low`), turned on by
  `conformance`. Under `security`, mutation breaks every field.
  `sensitive_data_exposure` judges every successful response whose status
  declares a body schema; the replay of an unpoisoned exposure is
  `inconclusive`. An object whose `type` is missing or a list naming `object`
  honors its `additionalProperties`. A secret a response returns is redacted from
  its own finding, and a sent credential never reaches a signature or a
  `rule_id`. `compare_runs` gains the caveats `strategy_differs` and
  `examples_differs`. A refused strategy's message names its canonical value
  ([Strategies](../../specforge-engine/strategies.md),
  [ADR-155](../adr/protocol.md#adr-155) to
  [ADR-161](../adr/core.md#adr-161)).

- **Report 1.22** — The analysis names its strategy canonically and the examples
  it asked of each endpoint. Additive; it ships with protocol `0.1.20`.
  `analysis.strategy`, the canonical strategy, right before
  `analysis.strategy_mode`, which keeps its label for older clients; and
  `analysis.examples_per_endpoint`, `null` when the runner honors no count or for
  an analysis stored before it was recorded. See the
  [Run Report](../../../user-guide/reports.md).

- **0.1.19** — A finding says what kind of defect it is, how serious, what
  happened in one sentence and the evidence behind it, live and read back, and the
  handshake carries the labels to show it with. Additive on the wire, with
  semantic changes. Each finding of `get_run` and `get_finding` carries
  `category`, `severity`, `summary`, `observation`, `request`, `response` and
  `control`, as the report's defects do; `stack_trace` is always `null` there and
  is deprecated, to be removed with the next minor. The `finding` event carries
  `category`, `severity` and `summary`. `hello` and `describe` carry
  [`vocabulary`](#vocabulary). `metrics.findings_refuted` is new. A load step
  measured on no samples has `degraded` `null`, and a ladder that judged no step
  makes the signal `degraded` with `load_unjudged`. A `resilience` run sends
  nothing to a `role_only` endpoint whose role no identity holds
  (`required_role_unheld`, `access_preconditions_unmet`). `settings.base_url` is
  published with its password, query values and fragment as `***`.
  `compare_runs` against a replay meets each defect with the replay's verdicts on
  the recorded defects of its own identity, and `after_count` counts those seen
  present. A run's or a replay's `base_url` with a query or a fragment is refused
  `INVALID_PARAMS`: it never worked, since the route was appended after it
  ([findings](../../specforge-engine/findings.md),
  [ADR-148](../../specforge-engine/adr/findings.md#adr-148) to
  [ADR-154](../adr/core.md#adr-154)).

- **Report 1.21** — Each finding carries its classification, its summary and its
  evidence, and the defects sort by severity. Breaking for a reader of
  `stack_trace`; additive otherwise; it ships with protocol `0.1.19`. Each defect
  and each unconfirmed finding carries `category`, `severity`, `summary`,
  `observation` (`expected`, `observed`, `location` `{scope, path}`, `marker`),
  `request` (`url`, `poisoned_zone`, `poisoned_field`, `attack_family`,
  `trigger_fields`), `response` (`content_type`, `headers`, `latency_ms`) and
  `control` (`status_code`, `latency_ms`, `error`); a finding stored earlier reads
  the four evidence fields back `null`. A replay carries `defect_verdicts`, one
  per defect the recorded run confirmed, and `judged` (`oracle_scope`,
  `recorded_defects`, `present`, `possibly_resolved`, `inconclusive`); a request
  verdict is `possibly_resolved` only where the replay could observe the recorded
  finding. Each step of a `transition_sequence` carries `payload`,
  `response_body` and `response_body_truncated`. `defects` and
  `unconfirmed_findings` sort by `severity`, then registry order.
  `metrics.findings_refuted`, `load_profile[].degraded` `null` and
  `load_unjudged` as in `0.1.19`. `defects[].stack_trace` is removed; it was
  always `null`. See the [Run Report](../../../user-guide/reports.md).

- **Report 1.20** — The report says where each endpoint's requests, findings and
  examples went, phase by phase, confirms a load degradation before reporting it,
  and names an incomplete contract. Additive; the protocol version does not
  change. Each endpoint, in the report and in `get_run`, carries `by_phase`,
  `findings_by_phase`, `by_attack_family` and `budget_by_phase` (`{planned,
  carried_in}` per phase), each `{}` when nothing was counted
  ([ADR-144](../../specforge-engine/adr/engine.md#adr-144)). Each `load_profile`
  step carries `remeasured`, the confirmation window, `null` when the step was
  measured once ([ADR-145](../../specforge-engine/adr/engine.md#adr-145)). The
  invariant `contract_completeness` is a 400 or 422 to a request that conforms to
  its contract, its declared rule naming the field the response blames as
  `<zone>.<field>` or `request`, labelled "Incomplete contract", ranked last, and
  explained by `explain_finding` with a fixed template
  ([ADR-143](../../specforge-engine/adr/engine.md#adr-143)).

- **Report 1.19** — The report names five security findings. Additive; the
  protocol version does not change. The invariants `information_disclosure`,
  `sensitive_data_exposure`, `reflected_payload`, `mass_assignment` and
  `input_induced_timeout`, each with a declared rule naming the field that
  triggered it as `<zone>.<field>` (`body.role`), or `response.<key>` for an
  exposed key, one finding per endpoint and field, and a rule label of its own.
  They rank right after `not_a_server_error`
  ([ADR-139](../adr/core.md#adr-139)).

- **Report 1.18** — The report names a success that accepted an invalid input, and
  an endpoint the engine failed on while the rest of the run went on. Additive; the
  protocol version does not change. The invariant `input_validation`: a 2xx that
  accepted a value outside the declared schema of the field its `rule_id` names,
  as `<zone>.<field>` (`query.limit`; `body.$` for a body that is not an object),
  one finding per endpoint and field. The truncation reason `engine_failure`: an
  endpoint whose exploration raised inside the engine was isolated, with the
  error's type and location in `detail`; the run explores the other endpoints and
  ends `truncated` ([ADR-125](../adr/core.md#adr-125)).
- **0.1.18** — An endpoint whose produced contract declared a risk flag and could
  not be used runs schema-only under the safety guard instead of being withheld.
  Additive on the wire, with semantic changes. Such an endpoint (an identity that
  does not match it, a fusion failure, a construct the projection does not support)
  keeps only its declared risk flags; the guard holds it as any other, naming the
  flag in `held_back_by`. `producer_exclusions[].disposition` and `contract_failed`'s
  `disposition` are `schema_only` for it, its `reason` naming the flags the guard
  still holds. `generate_contract` composes the mount prefixes it can read
  statically, writes a `requestBody` for a Go handler binding one struct with
  validation tags, and emits `started` before validating `repo_root`.
  `endpoint_failed.code` can be `SOURCE_UNREADABLE`. `fuzz`, `run_pipeline` and
  `replay` without `identities_path` read the one `specforge.toml` declares under
  `[project]`, and `ProjectState` carries `settings.identities_path`. The error
  `REPO_ROOT_INVALID` (`data`: `repo_root`, `reason`) answers a `repo_root` that does
  not exist or is not a directory. A `get_config` row's `layer` can be
  `environment`.
- **0.1.17** — A proposed fix can be applied to the tree its finding's run traced.
  Additive. `apply_finding_fix` (family `results`, destructive): `finding_id`,
  `fix_id`, `create_backup`; through `git apply` in a Git work tree, else by
  replacing each edit in place with a `.bak` copy; it answers `applied` or
  `conflict`, the tree untouched. The errors `FIX_EMPTY_OR_UNAPPLICABLE` and
  `FIX_APPLY_FAILED`. `get_finding`'s `fix` answers `applied`.
  `list_llm_models` answers `credential_env_vars` per provider.
- **0.1.16** — A finding can be explained in plain language and a model can propose
  a fix for it. Additive. `estimate_finding_explanation` and `explain_finding`
  (a fixed template, a stored explanation or a model, optionally with the handler's
  code), `estimate_finding_fix`, `propose_fix` (SEARCH/REPLACE edits checked
  against the traced tree, never written) and `get_finding_fix_patch`.
  `get_finding` answers `explanation` and `fix`. The errors
  `FINDING_EXPLANATION_FAILED`, `FINDING_FIX_FAILED`, `FIX_NOT_FOUND` and
  `STATIC_ANALYSIS_REQUIRED`; `endpoint_failed.code` can be `FRAMEWORK_ROUTE`.
- **0.1.15** — A project with no OpenAPI document can get one from its code.
  Additive. `generate_contract` scans `repo_root` without running it, writes an
  OpenAPI 3.1 document and loads it; with `use_llm`, an approved LLM discovers more
  routes and refines each one ([Operations](operations.md#generate-contract)). The
  error `CONTRACT_GENERATION_FAILED`. `list_llm_models` lists the models a
  provider's account can call, else its catalog.
- **0.1.14** — `get_config` publishes `paths.llm_env_file`, the `.env.local` the
  LLM layer reads, so a frontend can write the user's model and key there.
  Additive.
- **0.1.13** — `update_project` (family `session`) changes `name`, `openapi_spec`
  or `base_url` in `specforge.toml`, leaving the other sections and comments as
  written, and reloads the project. Additive.
- **0.1.12** — The catalog says what an operation needs and what it destroys.
  Additive. `requires: "analysis"` on `get_static_analysis`,
  `get_endpoint_static_analysis` and `get_llm_payload`; `destructive` on every
  operation, `true` on `apply_fix_plan` and `apply_prune_plan`. `shutdown` and
  EOF cancel, wait and exit; `max_in_flight` is `8`, and `$/cancelRequest`
  reaches a queued request. `run_pipeline`'s `contract` stage runs the session's
  loaded contract. `specforge.toml`'s `engine.*` values reach a run, checked like
  a request's; `engine.headers` refuses credential headers.
- **0.1.11** — A run shows, and can cancel, the production of its contracts,
  several endpoints at once. Additive. `contract_started`, `contract_finished`
  and `contract_failed` on `fuzz` and `run_pipeline`; `run.production_duration_ms`;
  option `inference.max_workers` (`1` to `16`, default `4`); `minimum` and
  `maximum` on `get_config` rows. `producer.max_cost_usd` is checked as each
  inference is admitted. The report document is `schema_version` 1.17.
- **0.1.10** — An `auth` run degrades per endpoint. Additive. Four
  `unprobed_reason` values (`owner_producer_missing`, `owner_chain_cyclic`,
  `owner_resource_unprovisioned`, `required_role_unheld`) and the signal cause
  `access_preconditions_unmet`; the run fails `EXECUTION_FAILED` only when no
  endpoint with a policy to cross could be crossed. A stateful run counts its
  shrink requests in `requests_shrink`. Nested resources link to their parent's
  bundle, and `minimal_payload` redacts the built-in credential names.
- **0.1.9** — The safety guard holds every spelling of a vetoed route and says
  who caused each hold. Additive on the wire, with one refusal: a `replay` of a
  recording made with `allow_side_effects`, or one that breached the guard,
  needs `allow_side_effects` (`SIDE_EFFECTS_CONSENT_REQUIRED`). `held_back_via`
  on each endpoint; `disposition` (`schema_only` or `withheld`) on each
  `producer_exclusions` entry. The report document is `schema_version` 1.16.
- **0.1.8** — `run_pipeline` produces its contracts once, in its `inference`
  stage, and `execution` runs what that stage produced; a refusal met before the
  engine fails the `inference` stage. Additive. `repo_root` on `run_pipeline`;
  `name`, `openapi_spec` and `base_url` on `init_project`, whose result carries
  `settings` and `spec_found`. A relative `producer.source_repo`,
  `producer.contracts_dir` or `identities_path` resolves against the project
  root.
- **0.1.7** — Inference cost is estimated, approved by token, and capped.
  Additive. `estimate_inference`, which calls no model; `producer.approval_token`
  and `INFERENCE_APPROVAL_REQUIRED`; `producer.max_cost_usd`; `data` on a failed
  `run_pipeline` stage; `run.inference_cost` (`{estimated, actual}`); option
  `inference.require_approval` (default `true`). The report document is
  `schema_version` 1.15.
- **0.1.6** — `hello` negotiates within the series from the floor `0.1.5`; an
  additive change bumps the patch and a breaking one the minor.
  `PROTOCOL_VERSION_MISMATCH` carries `oldest`. Additive. `producer.refresh` on
  `fuzz` and `run_pipeline`; an `inference` run whose store did not open is
  refused `CONTRACT_PRODUCER_FAILED`; `run.contract_cache` (`{hits, misses}`).
  The report document is `schema_version` 1.14.
- **0.1.5** — Every reader of a run says the same thing under the same name.
  Breaking for a frontend that reads the renamed keys or relies on absences: an
  analysis's `repo_hash` is `generated_against_repo_hash` in `list_analyses`,
  `get_analysis` and `get_run`; in the report document an endpoint's
  `crash_count` is `findings_confirmed` and an unconfirmed finding's
  `occurrences` is `represented_findings`. A missing fact is `null`, never `""`:
  the report's `held_back_by` and `unprobed_reason`; in `get_run`, an endpoint's
  `load_profile` is a list of steps (`[]` when no concurrency ladder ran) and a
  crash's `transition_sequence` is `null` for a crash a stateless run found (a
  stateful crash keeps a list, `[]` on its first step), instead of `[]`.
  Added: a per-endpoint `truncation` (`{reason, detail}`) in `get_run` and the
  report; `run.oracle_scope`; coverage's `reached_by_transition` and
  `reached_by_transition_endpoints`. In `compare_runs`, each caveat carries
  `detail` beside `reason`, and `reason` is always a token of the
  [result vocabularies](vocabularies.md#caveats), with `oracle_scope_differs`
  and `safety_breached` new. A run that reached a route the safety guard held
  back is stored as `safety_breached`; the operation and its `finished` event
  answer `safety_breached`, and `run_pipeline`'s execution stage ends `failed`
  (`stopped` when cancelled), live and in the reply. The report document is
  `schema_version` 1.13.
- **0.1.4** — Additive: nothing is removed or renamed, but `hello` must say
  0.1.4. In `list_runs` and `get_run`, a run's `truncation` gains `detail` and
  `target_down_verdict`; in `get_run`, each endpoint gains `by_category` and
  `held_back_transitions`; in `get_run` and `get_finding`, an unconfirmed finding
  gains `body_fingerprint` (`""` means the response had no body). The report
  document is `schema_version` 1.12. `target_down`'s description names both ways
  a run concludes the API is down: a failed liveness probe, or every circuit
  breaker open.
- **0.1.3** — `finding` catches up with what the engine knows while a run is in
  flight. Breaking for a frontend that reads `finding`: `finding_id` and
  `severity` are gone (neither has an honest source before a run is persisted),
  and `invariant` and `phase` arrive — the same vocabulary the persisted defect
  uses, so live findings correlate with the report. `endpoint_ref.number` becomes
  optional in events (a reload can leave an event about an endpoint the catalog
  does not number). The server also matches the contract where it did not:
  `target_down` carries `reason`, an operation sends a single `started`, and
  `endpoint_failed` carries the closed `code` plus a human `reason` instead of a
  class name.
- **0.1.2** — The contract catches up with what the server does. Breaking for a
  frontend that reads stages or the payload: `started`/`finished` carry
  `operation`; the stage vocabulary is `contract` / `static_analysis` /
  `inference` / `execution`; a stage ends `completed` / `failed` / `skipped` /
  `stopped`. `get_llm_payload` answers an `LlmPayload` with a `delivery`
  discriminant rather than always a file path. A cancelled run keeps and
  persists its evidence, so its document is not null and a cancelled
  `run_pipeline` answers with the stages already finished. Two new operations
  (`apply_prune_plan`, `apply_fix_plan`), a `requires` field on every operation,
  `deadline_ms` on `fuzz`/`run_pipeline`, and five new error codes. Parameters
  are coerced and validated, so a wrong type or an out-of-vocabulary enum answers
  `INVALID_PARAMS` instead of leaking an `INTERNAL_ERROR`.
- **0.1.1** — Three holes in the validator closed (a `progress` envelope was
  never validated; a token-less notification crashed instead of reporting;
  nothing checked an emitted `kind` against `capabilities.event_kinds`). Adds
  `fixtures/invalid/`. Contract hole closed: an `id` is never reused within a
  session.
- **0.1.0** — First version: framing, message shapes, the progress token, the
  event catalog, cancellation, the handshake, errors, endpoint reference and
  payload policy. Events are one method with a union by `kind` (the counter is
  `tick`); cancellation is `$/cancelRequest` only; the payload threshold is read
  from the handshake.
