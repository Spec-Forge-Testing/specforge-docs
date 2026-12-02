# Findings: taxonomy and evidence

A **finding** is one response that broke one of the engine's invariants. This page
says how a finding is classified, what it records about the breach, what evidence
travels with it, which states it can end in, and what is withheld from it before
it leaves the engine. The pipeline that groups and shrinks findings is in
[Engine internals](engine-internals.md#the-finding-pipeline); the wire shape of a
finding is in the [Run Report](../../user-guide/reports.md#the-reportjson-schema).

```mermaid
flowchart LR
    O["oracle verdict<br/><i>invariant · rule · observation</i>"] --> R[raw finding]
    R --> G["group by signature<br/><i>poisoned field · cause</i>"]
    G --> S["shrink<br/>+ control request"]
    S -->|reproduced| C["CrashReport<br/><i>redacted evidence</i>"]
    S -->|did not reproduce| F[flaky]
    S -->|control shows the signal| X["refuted<br/><i>with its control</i>"]
    S -->|never tried, or control unanswered| U[unverified]
    C --> K["core reads it<br/><i>category · severity · summary</i>"]
    F --> K
    U --> K
    X --> K
```

## One registry classifies every invariant { #taxonomy }

`INVARIANT_TAXONOMY` (`models/runtime/taxonomy.py`) holds one `InvariantInfo` per
`InvariantViolation` member. An entry fixes the invariant's `category`, its
`severity`, the `label` a frontend shows, its `rule_source` and, for an intrinsic
rule, the rule's text. Nothing is stored per finding: the core reads the registry
when it reads a finding, so a stored run is classified as the registry says today
([ADR-148](adr/findings.md#adr-148)).

The rule's text is what a finding breaks, and it travels in the finding's `rule`.
What a person reads about the invariant itself is another table,
`INVARIANT_SUMMARIES`: one sentence per invariant on what a finding of it
means, intrinsic and declared alike, which the core publishes as
`vocabulary.invariants[].summary`. The core publishes an intrinsic invariant's
rule as `vocabulary.invariants[].description`, `null` for a declared one.

The table is in registry order, which breaks ties within one severity. **Replay**
says whether a replay's contract-free oracles can see the invariant again
([ADR-154](../core/adr/core.md#adr-154)).

| Invariant | Category | Severity | Label | Rule source | Replay |
| --- | --- | --- | --- | --- | --- |
| `not_a_server_error` | `crash` | `high` | Server error | intrinsic: a response must never be a 5xx server error | yes |
| `unresponsive_endpoint` | `crash` | `high` | Endpoint unresponsive | intrinsic: an endpoint must answer its minimal valid request within the request timeout | no |
| `access_control` | `access` | `critical` | Access control bypass | declared | no |
| `mass_assignment` | `security` | `high` | Privileged field accepted | declared | no |
| `sensitive_data_exposure` | `security` | `high` | Sensitive data in response | declared | yes, when the request was poisoned |
| `information_disclosure` | `security` | `medium` | Internal details leaked | declared | yes |
| `reflected_payload` | `security` | `medium` | Input reflected unescaped | declared | yes |
| `input_induced_timeout` | `security` | `medium` | Input-induced timeout | declared | yes, except rule `request` |
| `semantic_property` | `business_rule` | `high` | Business rule broken | declared | no |
| `state_transition` | `business_rule` | `high` | Broken state transition | intrinsic: a follow-up request on a produced resource must return the status the transition expects and echo the values it set | no |
| `expected_rejection` | `business_rule` | `medium` | Case accepted, rejection expected | declared | no |
| `expected_acceptance` | `business_rule` | `medium` | Case rejected, acceptance expected | declared | no |
| `input_validation` | `contract_hygiene` | `medium` | Invalid input accepted | declared | no |
| `response_schema_conformance` | `contract_hygiene` | `medium` | Response breaks its schema | intrinsic: a response body must match the schema declared for its status code | no |
| `contract_completeness` | `contract_hygiene` | `low` | Valid request rejected | declared | no |
| `content_type_conformance` | `contract_hygiene` | `low` | Content-Type mismatch | intrinsic: a response body must carry the declared Content-Type | no |
| `undeclared_response_field` | `contract_hygiene` | `low` | Undeclared response field | declared | no |
| `status_code_conformance` | `contract_hygiene` | `info` | Undeclared status | intrinsic: a response must carry a status code the contract declares | no |
| `latency_sla` | `performance` | `medium` | SLA exceeded | intrinsic: a clean response must arrive within the run's latency SLA | no |
| `latency_degradation` | `performance` | `medium` | Degrades under load | intrinsic: a clean response's latency must not grow with concurrency beyond the run's tolerance | no |
| `resilience_degradation` | `crash` | `medium` | Breaks on malformed transport | intrinsic: a deliberately broken request must be rejected cleanly, never with a 5xx or a dropped connection | no |

A **declared** rule comes from the contract: a business rule, an access policy, or
the field the finding names as `<zone>.<field>` (`body.role`). Its id is the
finding's `rule_id`, so one endpoint reports one finding per rule. An
**intrinsic** rule is the invariant's own; its id repeats the invariant. An
`access_control` finding of a caller of another tenant names the rule
`tenant_isolation`, which the project's identities declare
([Tenant isolation](tenant-isolation.md)); one of a caller holding a required role
without a required attribute names the rule `required_attribute`
([Execution modes](execution-modes.md#required-attributes)). The two seed-case invariants cite the
seed case itself, its `id` as the rule's; a case's request judges the business rule
the case names first ([Business rules](business-rules.md#seed-cases)). Only
`access_control` is **identity-scoped**: the identity that sent the request tells
two of its findings apart ([ADR-106](adr/engine.md#adr-106)).

`undeclared_response_field` is **opt-in**: it judges only under a strategy that
turns it on, which among the built-ins is `conformance`
([Strategies](strategies.md#opt-in-oracles)). A JSON response breaks it when an
object whose declared schema names its properties, and does not admit extra ones,
holds a key it does not declare; a secret-looking key is left to
`sensitive_data_exposure`. Its rule is the schema path of the shallowest such
object, built from declared names only: `response` for the body's root,
`response.owner` for a declared nested object, never a key the server chose
([ADR-157](adr/strategies.md#adr-157)).

`sensitive_data_exposure` judges every successful response by four rules
([Secrets in responses](secrets-in-responses.md)). An **undeclared secret**, rule
`response.<key>`, is a secret-looking key the object holding it does not declare,
judged on every successful response whose status declares a body schema, and on
the successful response to a poisoned request whether or not one is declared. A
**stored secret**, rule `stored_secret.response.<key>`, is a password hash, a
salt or a private key the response returns, judged on every successful response of
an endpoint that declares a response, **declared or not**
([ADR-232](adr/findings.md#adr-232)). A **password field**, rule
`format_password.response.<key>`, is a field a schema of the endpoint declares
`format: password` that the response returns holding a secret. **Another
identity's credential**, rule `foreign_credential`, is a credential of another
identity of the run returned to its caller. A replay, which judges without a contract,
can see an undeclared secret again only when the recorded request was poisoned
([ADR-158](adr/findings.md#adr-158)).

`unresponsive_endpoint` is reported by the `stateless` runner itself, not by an
oracle: an endpoint whose minimal valid request times out three times while the API
answers its liveness probe ([Endpoints that never answer](unresponsive-endpoints.md)).

`FindingCategory` and `Severity` are closed; their meanings are in the
[result vocabularies](../core/protocol/vocabularies.md#category). `Severity` is
declared from the most severe to the least, and its `rank` is that position: the
report sorts its defects by it.

## The observation { #observation }

Every oracle verdict carries an `Observation`: four slots that say what broke, in
the same shape for every invariant ([ADR-149](adr/findings.md#adr-149)).

| Slot | Holds |
| --- | --- |
| `expected` | What the contract or the invariant expected: a declared keyword and its value, the declared statuses, an SLA, an access policy. |
| `observed` | What the response, or the request as the server read it, actually held. |
| `location` | Where in the exchange the observed value lives: a `scope` and a `path`, or `null` when the observation names no place. |
| `marker` | What kind of breach it is, when the invariant has several: an access policy, a disclosure marker, an attack family, `echo` or `status`, `loc` or `message_key`, `connection_dropped`, `confirmed`. |

`LocationScope` fixes how `location.path` reads:

| Scope | `path` is |
| --- | --- |
| `request_field` | `<zone>.<dotted.path>`, spelled as a rule id (`body.user.email`) |
| `response_body` | An RFC 6901 pointer into the response body; `""` is the whole body |
| `response_header` | The lower-case header name |
| `load_step` | The concurrency of the load step |
| `caller` | The label of the identity that sent the request |
| `follow_up` | `<METHOD> <path>` of the follow-up request |

What each invariant puts in the slots:

| Invariant | `expected` | `observed` | `location` | `marker` |
| --- | --- | --- | --- | --- |
| `not_a_server_error` | — | the status, or the transport error | — | `connection_dropped` when the connection was cut |
| `unresponsive_endpoint` | — | the milliseconds the third minimal valid request waited | — | — |
| `access_control` | `{policy, owner}`, `{policy, roles}` (a list, with `role` beside it when the policy names exactly one; a finding stored with `role` alone still reads), `{policy, roles, attributes, missing_attributes}` for a holder of a role without a required attribute (`role` beside them when the policy names one), `{policy, invalid_credential}`, or `{policy, invalid_credential, creator, tenant, caller_tenant}` for a caller of another tenant | the status | `caller` (none when anonymous) | the policy |
| `mass_assignment` | — | the value echoed back | `request_field` `body.<path>` of the key (`body.role`, `body.user.role`) | — |
| `sensitive_data_exposure` | — | the pointer of every undeclared secret key, of every stored secret key, or of every password field, in order of appearance; for `foreign_credential`, the labels of the identities whose credential it shows | `response_body` `""`; `caller` for `foreign_credential` | — |
| `undeclared_response_field` | each schema path holding an undeclared key, with the property names it declares | `{pointers, omitted}`: the first 20 pointers of undeclared keys, and how many more | `response_body` `""` | — |
| `information_disclosure` | — | the fragment that leaked | the poisoned field (none: the [whole request](disclosure.md#scope)) | the [disclosure marker](disclosure.md#markers) |
| `reflected_payload` | — | the reflected text | the poisoned field | the attack family |
| `input_induced_timeout` | — | the elapsed ms | the poisoned field (none for a valid value) | — |
| `semantic_property` | — | `{field: value}` for each field the rule references; a response rule's reference to the request is keyed `request:<field>` | — | the property class |
| `state_transition` | the expected statuses, or the value sent | the status, or the value echoed; `null` when the response left it out | `follow_up`, or the `response_body` pointer | `status`; `echo` for a value returned changed; `echo_missing` for a value the response left out; `echo_overwritten` for a later read returning what another resource of the sequence was sent ([ADR-208](adr/runners.md#adr-208)) |
| `input_validation` | `{keyword: declared}` of the first mismatch, `pattern` and `format` included | the value sent, on a text wire the text sent (`"+4"`) | the poisoned field | `partly_enforced_rule` or `unenforced_inferred_rule` for a rule only the produced contract declares ([Witnesses](witnesses.md#what-it-reports)) |
| `response_schema_conformance` | `{keyword: declared}` | the value at the pointer | `response_body` pointer | — |
| `contract_completeness` | — | the server's message for the field it blames | the blamed field (none: the whole request) | `loc` or `message_key` |
| `contract_completeness`, a [rule only the produced contract declares](witnesses.md) | `{keyword: declared}` | the value sent | the poisoned field | `inferred_rule`; `inferred_rule_database_error` when the rejection's body shows a [database error](witnesses.md#what-it-reports) |
| `content_type_conformance` | the declared type | the received type, or `null` | `response_header` `content-type` | — |
| `status_code_conformance` | the declared status keys | the status | — | — |
| `latency_sla` | the SLA in ms | the latency in ms | — | `slow_only_under_load` when its request, sent alone after the load, came back within the SLA ([ADR-210](adr/findings.md#adr-210)) |
| `expected_rejection`, `expected_acceptance` | the outcome the seed case expects (`rejected` or `accepted`) | the status | — | — |
| `latency_degradation` | `{p95_ms, baseline_concurrency, baseline_p95_ms}` | the confirmed step's p95 | `load_step` | `confirmed` |
| `resilience_degradation` | — | the status, or the transport error | — | the chaos attack |

### The summary sentence

The core turns the observation into one sentence, `summary`, each time it reads a
finding ([ADR-153](../core/adr/core.md#adr-153)): in the report, in `get_run` and
`get_finding`, and in the `finding` event. For example:

- `` `GET /users/{id}` answered 200 with undeclared secret fields: `/password_hash`, `/user/tokens`. ``
- `` `GET /articles` returned `/articles/0/body`, which its contract does not declare. ``
- `` `GET /search` did not answer within 10007.5 ms to `query.factor = 127`; the control request answered 200 in 402.4 ms. ``

A value is shown as compact JSON, clipped to 48 characters; a withheld value reads
`***`. A finding that did not confirm says so at the end: "observed once; it did
not reproduce", "observed once; the run stopped before retrying it", or "observed
once; nothing to judge it against" when its control request got no answer or an
answer that cannot judge it. A `mass_assignment` finding says which: "the request
was not accepted" or "the response held nothing to echo", with the control's
status. A
finding stored without an observation still gets a sentence:
"`` `METHOD /path` `` broke *label* with *status*."

## The evidence { #evidence }

Besides its reproducer (`minimal_payload`, `sanitized_headers`, `response_body`),
a `CrashReport` carries three evidence objects (`models/runtime/evidence.py`).
They are built in `build_crash_report` and nowhere else, so they pass through the
same redaction.

| Object | Fields | What it says |
| --- | --- | --- |
| `RequestEvidence` | `url`, `poisoned_zone`, `poisoned_field`, `attack_family`, `trigger_fields` | Where the request went (no userinfo, no query, no fragment: the query is in the payload), the field it drew outside its schema, the payload family it used, and the fields whose values the shrink found the finding needs. |
| `ResponseEvidence` | `content_type`, `headers`, `latency_ms` | What the response carried besides its status and body. |
| `ControlEvidence` | `status_code`, `latency_ms`, `error`, `source`, `attribution`, `peer`, `occupancy`, `known_answer`, `identity_label` | What the control request the finding was judged against got back, and the further controls it led to ([Control requests](control-requests.md#evidence)); `null` when no control applies. |

`trigger_fields` are the top-level fields where the minimal payload differs from
the simplest payload the same phase draws, spelled `<zone>.<field>`. A stateful
finding's `transition_sequence` lists the steps before the failing one; each step
carries its `method`, `path`, `status`, its `payload` by zone and its
`response_body`, both redacted.

An unconfirmed finding carries the `observation`, `request` and `response` of the
first member of its group (`FirstSeenEvidence`), redacted the same way, and what
that member sent: its `payload`, by zone, and its `sanitized_headers`, redacted
like a report's `minimal_payload` and `sanitized_headers` and never cut for size.
The core shows them as `observed_payload` and `observed_headers`.

## Signature and cause { #signature }

Raw findings group by `FindingSignature`: endpoint, phase, invariant, status,
identity (for `access_control` only), rule id, body fingerprint and the
**poisoned field**. Two fields that break one endpoint the same way are two
findings, and a nested field is named by its path (`user.email`,
[Field addressing](field-addressing.md#a-fields-path)).

A sent credential never reaches a signature: the body fingerprint reads a JSON
body's top-level keys, and the rule id, with every credential the request sent
scrubbed.

A group whose requests poisoned no field (a finding of the `valid` phase, for
instance) can still hide two causes. After the first faithful representative is
shrunk, the engine walks the other members ([ADR-150](adr/findings.md#adr-150)):

1. A member that sent the representative's values in every trigger field is
   explained, at no cost.
2. Otherwise a probe sends the representative's minimal payload with the member's
   values in the trigger fields. If it still reproduces, the member is explained.
3. Otherwise the member is shrunk as a second representative, holding those
   fields, on half the shrink budget. It becomes a report of its own only if its
   trigger fields differ from the first one's.

A group spends at most `CAUSE_PROBES_PER_SIGNATURE` (3) probes and
`MAX_REPRESENTATIVES_PER_SIGNATURE` (2) shrinks. Every request the walk sends
counts in `requests_shrink`.

**Which members are tried.** Confirming a group tries its members taking their
identities in turn: the first member of each identity, then the second of each,
and so on, the members of live identities first. It stops at two members, unless
every one that missed did so on a re-send answered with another status than the
finding's, neither refusing its credential nor a permission: then it goes on to
`MAX_REPRESENTATIVES_WHEN_ANSWERED_OTHERWISE` (6). A finding observed under several
identities is so tried under each before the group gives up.

## Finding states { #states }

| State | Meaning | Counted in |
| --- | --- | --- |
| `confirmed` | The shrunk payload reproduced the finding, and a control request, when its invariant has one, did not show the same signal. | `findings_confirmed` |
| `llm_suspicion` | Reproduced exactly as a confirmed finding, but the rule it stands on is one the model assumed: its `grounds.basis` is `assumed`. Listed as an `LlmSuspicionFinding`, never as a defect, and never in the signal. | `findings_llm_suspicions` |
| `flaky` | The shrunk payload did not reproduce it. The report shows what that re-send got back in `resend` ([Run detail](../core/protocol/run-detail.md#resend)). | `findings_flaky` |
| `unverified` | Never checked: the run stopped first or the member was never attempted (`untried` says why), its control request got no answer (a timeout, a refused connection) or an answer that cannot judge it (a rejection, a success with nothing to echo in), so there is nothing to judge it against, or its re-send was refused a permission its own request had (below). | `findings_unverified` |
| `refuted` | The shrunk payload reproduced it, and its control request showed it is not a defect: the input was not the cause, or the rejection was a conflict with stored state. Listed as a `RefutedFinding` with that control, never as a defect. | `findings_refuted` |

The five states are the members of `FindingState`.

**A re-send refused a permission is not a miss.** A re-send answered `403` where
the finding's own request got neither `401` nor `403` did not test the finding: the
run lost a permission between the two (`lost_a_permission`,
`runtime/findings/resend_refusal.py`). Unless another member of its group
confirms it, the finding is `unverified`, not `flaky`, and keeps that re-send as
its evidence. A `resilience` finding is left so only when every emission of its
attack sent again was refused. An `access_control` finding never is, since `403`
is the answer it expects, and a `401` is a refused credential, which the session
watch handles ([ADR-249](adr/findings.md#adr-249)).

**Which reproduced findings are suspicions.** Every verdict that cites a
producer's rule carries that rule's grounds: the inferred keyword the poisoned
value broke, the business rule the verdict names, the seed case's expectation, or
the access policy, unless the specification's own security already requires a
credential. A finding of an invariant that stands on the very rule it cites
(`rests_on_its_rule` in the registry: `input_validation`, `contract_completeness`,
`semantic_property`, `expected_rejection`, `expected_acceptance`, `access_control`)
settles as an LLM suspicion when that rule's `basis` is `assumed`, a rule the
model called stated and could not back included. A rule the specification
declares, a stated one, and one no producer grounded keep the finding `confirmed`
([ADR-202](adr/findings.md#adr-202)).

Two rules keep a suspicion from hiding a defect. A value that breaks several
inferred keywords of a field rests on the firmest: when the first keyword broken
is assumed, the finding cites the first broken keyword the producer did not
assume ([ADR-211](adr/findings.md#adr-211)). And where one invariant subsumes
another on the same response, the subsuming finding hides the other only when it
stands at least as firm, so one response can give a defect and a suspicion, both
reported. A seed case expecting acceptance is judged only on a rejection of its
own values: a rejection naming only a field the case leaves free, or refusing what
the store holds, is judged as a rejected valid request instead, and one refusing
values the run already saw accepted at the endpoint is left unverified
([ADR-203](adr/findings.md#adr-203)). A `null` the case sets never counts among
those values: a case whose every value but its `null`s was accepted before is left
unverified, and one setting only `null`s stays a finding.

Each mode reaches the states its own way ([ADR-192](adr/findings.md#adr-192)):

| Mode | How a finding gets its state |
| --- | --- |
| `stateless` | The shrink and, when its invariant has one, the control request. |
| `stateful` | The minimal sequence re-sent, then the same control at its last step. |
| `performance` | A latency finding (`latency_sla`, `latency_degradation`) and a crash (`not_a_server_error`, `resilience_degradation`) are reported as observed: the measurement or the crash is its own evidence, and a degradation is measured twice first. Every finding judged against the contract goes through the stateless shrink and control, so it can end `flaky`, `refuted` or `unverified`. |
| `resilience` | `confirmed` or `flaky` by resending its attack; never `refuted` ([Run depth](run-depth.md#confirming-a-server-error)). |
| `auth` | An `access_control` finding is `confirmed`: the crossing is its control. A caller of another tenant is `confirmed` only on a read its controls and its re-send stand ([Tenant isolation](tenant-isolation.md#controls)). A crash a crossing provokes is `confirmed` as observed. Any finding judged against the contract is `unverified`, since the crossing controls no such invariant. |

**Control requests** ([ADR-151](adr/findings.md#adr-151)). `mass_assignment`,
`input_induced_timeout`, `contract_completeness` and, on a rule only a produced
contract declares, `input_validation` are confirmed against one, in stateless,
stateful and `performance` runs alike. Each row of `CONTROL_CHECKS` declares which answers can judge its
finding (`ControlCheck.judges`, [ADR-182](adr/findings.md#adr-182)). A judgeable answer
refutes or confirms; an answer that cannot judge, like no answer at all, leaves the
finding `unverified` with that control as its evidence. The payloads, what a control
may send and what each verdict rests on are on
[Control requests](control-requests.md).

A refuted finding carries the control that refuted it: for a whole-request
rejection, the request that was accepted. An unverified finding whose control got
no answer carries that control's `ControlEvidence`, so a reader sees why it stayed
unverified ([ADR-167](adr/findings.md#adr-167)).

**A timeout on a valid value.** When a streak of timeouts no oracle judged reaches
the infrastructure threshold with the target alive, the engine sends the
endpoint's minimal valid payload as a control. If it answers in time, each timeout
of the streak becomes an `input_induced_timeout` finding with the rule `request`,
and the exploration goes on. If it does not, a `stateless` run sends it twice more,
each after a longer wait: answered, the timeouts are judged as above; timed out
a third time at a live target, the endpoint is one `unresponsive_endpoint` finding
and stops with `endpoint_unresponsive` ([Endpoints that never
answer](unresponsive-endpoints.md)). A `performance` run stops the endpoint with
`infrastructure_abort` at the first timed-out control. The stateful mode does not
do this: its streak spans endpoints, so there is no single request to control
against.

### A target that went down { #target-down }

A `stateless` or `performance` run cut `target_down` may still hold findings to
confirm. Before it leaves them `unverified`, it waits for the target to answer a
`HEAD` again, 30 seconds at most (`TARGET_REVIVAL_WAIT_S`), its pauses and its
`HEAD`s counted alike.

- **The target answers.** Those findings are confirmed as in any other run, and the
  run still ends `aborted` with the same `truncation`: what was left unexplored
  stays unexplored. Such a run says `confirming` while it confirms.
- **It does not.** Every one stays `unverified` with `untried` `run_stopped`.
- **A timeout is not re-sent to a target just back.** A finding of
  `input_induced_timeout` or `unresponsive_endpoint` stays `unverified` with
  `untried` `run_stopped`: a server recovering is slow for reasons of its own.
- **Down again.** After each group it re-sends, the run probes the target the way it
  judged it down (up to three `HEAD`s). Down again, that group is `unverified`, never
  confirmed, with `untried` `target_down_again`, and every later group is
  `unverified` with `run_stopped`, with no second wait.
- **A cancellation** during the wait or a probe ends it at once: the group just
  re-sent is `unverified` with `run_stopped`, and nothing more is sent.

In a `performance` run the latency and crash findings reported as observed are
judged before the wait and without it. The waiting and the probing live in
`runtime/runners/target_revival.py`.

## Redaction { #redaction }

A finding is meant to be shared. Before it leaves the engine, every value it
carries passes four filters ([ADR-152](adr/findings.md#adr-152)). The trace keeps
the raw exchange.

**By name.** One predicate, `is_sensitive_field_name` (`shared/sensitive_names.py`),
decides whether a field or header name holds a secret. The
`sensitive_data_exposure` oracle uses the same predicate, so what the engine
reports as a leaked secret is exactly what it withholds from its own evidence. A
name is sensitive when:

- after folding case, `_` and `-`, it is a known credential (`password`, `token`,
  `access_token`, `api_key`, `authorization`, `cookie`, `session_id`,
  `private_key`, ...);
- one of its words holds a secret stem (`password`, `passwd`, `passphrase`,
  `passcode`, `totp`, `secret`, `token`, `session`, `sessid`, `credential`, `jwt`,
  `bearer`, `csrf`, `xsrf`), in snake, kebab or camel case, plural or run together;
- it spells a compound stem once its separators are removed (`apiKey`,
  `signing_key`, `client-assertion`, `recovery_code`, `connection_string`, ...);
- it has `pwd`, `otp` or `sid` as a word of its own, or names a hashed secret such
  as `password_hash` or `pin_salt`.

A token beside `count`, `page`, `next`, `cursor`, `limit`, `total`, `usage` and
similar words is a counter or a cursor (`next_page_token`, `max_tokens`), and a
session beside `count`, `name`, `length`, `duration` or `timeout` is an attribute
of one: neither is withheld, and neither is `secretary`. The endpoint's declared
`sensitive_fields` are withheld too, and so is every field a schema of the
endpoint, in the request or a response, declares `format: password`, at any depth.
A replay's `exchange` withholds the fields the recorded run withheld, before those
the stored contract declares.

**By location and slot.** An observation is withheld slot by slot. When its
`location` names a sensitive request field, response pointer or response header,
the slots that hold a value the exchange carried read `***`; a latency, a status,
a declared keyword or an SLA is never withheld. `EXCHANGED_SLOTS`
(`runtime/findings/redaction/exchanged_slots.py`) fixes, per invariant, which slots carry an
exchanged value: `observed` for `mass_assignment`, `reflected_payload`,
`semantic_property`, `input_validation`, `response_schema_conformance` and
`contract_completeness`; both for `state_transition`; none for the rest. A dotted
key in a semantic rule's `observed` map is withheld when any of its segments is
sensitive.

**By credentials.** Response headers named `set-cookie`, `www-authenticate`,
`proxy-authenticate`, `authorization`, `cookie` or `x-api-key`, the run's
credential headers and any header with a sensitive name read `***`. Every
credential a request of the finding sent (its credential headers and URL userinfo,
in every derived form and per-character encoding,
[ADR-109](adr/engine.md#adr-109)) is scrubbed wherever it appears.

**By value.** Every value withheld by name from the request, from the failing
response (its body and its headers), and from the earlier steps of a stateful
finding (what they sent and what their responses returned, `Set-Cookie`
included), is scrubbed from the rest of the finding: a token the response returns
under `token` and copies under a neutral key or into a `Location` header reads
`***` in both places. A value the response returned is scrubbed by value only
when it is a text of at least 8 characters; a shorter one stays withheld by name. A text equal to
a withheld text is replaced whatever its length; a withheld value of at least 8
characters is also scrubbed wherever a text spells it. A number or a boolean is
never withheld for equalling one.

**The reproducer rule.** `minimal_payload` and `sanitized_headers` withhold their
sensitive fields by name and every credential, and scrub what earlier steps
exchanged, but keep the failing request's other values: they are what reproduces
the finding.

**The URL.** `request.url` drops userinfo, query and fragment, and spells the
route with the path values as the redacted payload shows them: a sensitive path
parameter reads `***` in the URL as it does in the payload.

## Adding a new invariant

1. Add the member to `InvariantViolation` (`models/runtime/invariant.py`).
2. Add its entry to `INVARIANT_TAXONOMY`, at the place that ranks it within its
   severity: `_intrinsic(category, severity, label, rule, contract_free=...)` for a
   rule the invariant states, `_declared(category, severity, label,
   contract_free=...)` for one the contract states.
3. Add its entry to `EXCHANGED_SLOTS`: which slots hold a value the exchange
   carried.
4. Have its oracle return an `Observation`, and test what each slot holds.
5. In the core, add the member to `finding_summary.Invariant` and a
   `SentenceStrategy` to `SENTENCES`. Without one, the finding reads the fallback
   sentence.
6. If the invariant should judge only when a strategy asks for it, register its
   oracle with `opt_in` among its needs and name it in that strategy's
   `optional_oracles` ([Adding an opt-in oracle](strategies.md#adding-an-opt-in-oracle)).
7. Give it a one-sentence summary for a person in `INVARIANT_SUMMARIES`
   (`models/runtime/invariant_summaries.py`), and register the oracle that
   reports it with `reports` and `needs`, so what each runner variant can report
   includes it ([What a run can find](reportable-invariants.md)). A test fails
   while an invariant has no summary, the invariant-claims gate while no oracle or
   runner reports it, and the reachability gate while a variant that publishes it
   has no target that makes its run report it.

`TestNewInvariant`, in the engine's extensibility gate, fails while step 2 or 3 is
missing, and a core test holds `finding_summary.Invariant` to the engine's
members. The catalog's `vocabulary.invariants` lists the new invariant with no
change to the core.
