# Result vocabularies

The envelope does not type an operation's `result`, so the schema cannot list the
values a result field may take. The fields on this page are the ones a frontend
is expected to **branch on**: each takes only the values listed here, every one
of them may appear, and a new value is a protocol change with its own changelog
entry. This page is the one place they are enumerated; the other pages link here.

Where the same concept appears in a reply and in the report document that
`fuzz`, `replay` and `run_pipeline` answer with, it has the same name and the
same values in both. A missing fact is `null`, never an empty string; an empty
collection is `[]` or `{}`.

These tables are the human version. The machine version, with the label of every
value, travels in the handshake's [`vocabulary`](handshake.md#vocabulary).

## `run.status` { #run-status }

How a stored run ended. In `list_runs`, `get_run` and the report document's
`run`.

| Value | Meaning |
| --- | --- |
| `completed` | The run went through its whole plan. |
| `truncated` | The run was cut short (`run.truncation` says why) and holds what it gathered until then. |
| `aborted` | The API went down, or a stateful chain could not be honored. |
| `cancelled` | The client asked the run to stop (see [cancellation](events.md#cancellation)). |
| `safety_breached` | Requests reached a route the safety guard held back; the run is kept, with that evidence. |

A run that fails outright is never stored, so `failed` is not a `run.status`.
The persistence layer stores these five values under a CHECK constraint.

The [operation status](#operation-status) is not the run's verdict: `completed`
there means the operation ran and answered a document, and a `truncated` run
answers it too. Read the verdict from `run.status` and `run.signal`; a
`truncated` run's signal is always `degraded`, with
[`run_truncated`](#signal-causes) among its causes.

## `run.comparability` { #comparability }

Whether this run's defects can be compared with another run's.

| Value | Meaning |
| --- | --- |
| `comparable` | The run can be compared as it is. |
| `truncated` | The run was cut short. |
| `aborted` | The run was aborted. |
| `cancelled` | The run was cancelled. |
| `safety_breached` | The run breached the safety guard. |
| `reduced_fidelity` | A replay that did not reproduce its trace exactly. |
| `unknown_status` | The run carries a status this build does not know. |

## `run.oracle_scope` { #oracle-scope }

Which oracles judged the run's responses. Two runs judged by different scopes
report different kinds of defect.

| Value | Meaning |
| --- | --- |
| `contract` | Every check the contract makes possible. |
| `contract_free` | Only the checks that need no contract, which is what a replay runs. |

The persistence layer stores these two values under a CHECK constraint.

## `truncation.reason` { #truncation-reason }

Why a pass stopped before its plan was exhausted. The run carries it in
`run.truncation`, and each entry of `endpoints` carries its own in `truncation`,
set when that endpoint's pass was cut short whether or not the run was.

| Value | Meaning |
| --- | --- |
| `infrastructure_abort` | Too many timeouts or transport failures in a row. |
| `deadline_exceeded` | The time budget ran out. |
| `target_down` | The API stopped answering; [`target_down_verdict`](#target-down-verdict) says how the run concluded it. |
| `state_link_abort` | A stateful chain could not be honored: a fault of the harness, not of the API. |
| `generation_exhausted` | No request could be generated for the endpoint. |
| `engine_failure` | The engine itself raised while exploring the endpoint; it was isolated and the run went on. |
| `pass_limit_reached` | A stateful run that kept making progress stopped at its limit of passes. |
| `flaky_generation` | A stateful run's passes kept ending because the target answered differently from an earlier test case, so it stopped before a clean pass. No endpoint caused it: `run.truncation.endpoint_id` is `null`, and the `truncated` event carries no `endpoint`. |
| `cancelled` | The client asked the run to stop. |
| `credentials_lost` | Every identity the run sends under lost its credential mid-run, so it stopped exploring rather than send anonymously. It still confirms what it found anonymously or under an identity it did not watch; what a retired identity found stays `unverified`. The endpoint named is the one the run was sending to when the last identity was retired; when the re-check of the identities before the endpoints that end the session finds the last one lost, the run explores none of those and names the last endpoint it sent to before that re-check, in every mode. Each [`credential_lost`](events.md#the-event-catalog) event names, in `after`, the operation suspected of ending its identity's session. The API may be perfectly healthy ([Identities and sessions](../../specforge-engine/sessions.md#watch)). |
| `endpoint_unresponsive` | A `stateless` run's endpoint left its minimal valid request unanswered within the request timeout, sent three times, each after a longer wait, while the API kept answering its liveness probe. The endpoint is reported as one `unresponsive_endpoint` finding and its exploration stops; the run goes on to the other endpoints and ends `truncated`, naming that endpoint. In a `performance` run the same hang is still `infrastructure_abort` ([Endpoints that never answer](../../specforge-engine/unresponsive-endpoints.md)). |

Every reason but `flaky_generation` names the endpoint the run was exploring in
`run.truncation.endpoint_id`. `detail` beside it is free text for a person, or `null`. For `engine_failure` it
names the error's type and where it was raised (`<type> @ <file>:<line>`); the
message and the traceback are in the core's stderr log, never in the report.

## `target_down_verdict` { #target-down-verdict }

How the run concluded the API was down. It sits on `run.truncation` and is set
only when the reason is `target_down`.

| Value | Meaning |
| --- | --- |
| `liveness_probe_failed` | A liveness probe against the API failed. |
| `circuit_breakers_open` | Every endpoint the run had sent requests to opened its circuit breaker. |

## Coverage dispositions { #coverage }

Every endpoint of an analysis falls into exactly one disposition, and `coverage`
counts each one: in `get_run` under `coverage.counts`, in `list_analyses` and
`get_analysis` under `coverage`, and in the report document flat in `coverage`
(`null` for a replay).

| Value | The endpoints that were... |
| --- | --- |
| `targeted` | Declared and fuzzed. |
| `excluded` | Declared, and rejected by the compiler or, in a run recorded by a core older than `0.1.18`, [withheld](#producer-exclusion-disposition); `excluded_endpoints` lists each with its `reason`. |
| `filtered` | Declared, and left out by the run's endpoint selection. |
| `reached_by_transition` | Never declared, and reached only by a stateful transition; `reached_by_transition_endpoints` lists each as `{method, path}`. |

`declared` is `targeted + excluded + filtered`: an endpoint reached by a
transition is never counted as declared. The persistence layer stores these four
values under a CHECK constraint.

### `coverage.endpoints_never_succeeded` { #endpoints-never-succeeded }

Each targeted endpoint, as `{method, path}` in method-then-path order, that got at
least ten responses and none of them a `2xx` or a `3xx`: the target refused every
request the run sent there, as a `DELETE` whose ids never exist, so the run
verified nothing past that refusal. In `get_run`'s `coverage` and the report
document's `coverage`; `[]` when there is none, and always in an `auth` or a
`resilience` run, which sends requests meant to be refused. The endpoint's
`by_category` counts them: its responses are its `success`, `contract_violation`,
`client_error` and `server_error`, and a `2xx` or `3xx` is a `success` or a
`contract_violation`. An endpoint that raises
[`credentials_refused`](#signal-causes) is left to that cause and not listed.

It informs and never degrades the run: a run whose only issue is this list stays
`clean`. The HTML report lists them under **Endpoints that never succeeded**, with
the next thing to do: give those endpoints data the target accepts, such as ids
that exist and identities allowed to call them, then run again.

```json
"coverage":{"…":"…","endpoints_never_succeeded":[{"method":"DELETE","path":"/articles/{slug}"}]}
```

## `producer_exclusions[].disposition` { #producer-exclusion-disposition }

What the run did with an endpoint whose produced contract it could not use. In
`get_run` and the report document's `producer_exclusions`, beside `method`,
`path` and `reason`.

| Value | Meaning |
| --- | --- |
| `schema_only` | The endpoint stayed targeted and was fuzzed from its schema alone. When the unusable contract declared a risk flag, the `reason` ends `; the safety guard still holds its declared <flags>`, and the guard holds the endpoint in the modes it would hold a usable contract's (`held_back_by` on its entry of `endpoints`). |
| `withheld` | Only in runs recorded by a core older than `0.1.18`: its contract declared a risk flag and could not be used, so it was never fuzzed as a target; the coverage also counts it `excluded`, with a `reason` starting `withheld:`. |

Every failure leaves the endpoint `schema_only`: one before a validated contract
exists (an inference error, an output that failed validation, a vanished cache
entry, the cost cap, an untraced endpoint), and one after it, when adopting the
contract failed (an identity that does not match the endpoint, a fusion failure,
or a construct the projection does not support). Only the second can carry the
contract's declared risk flags to the safety guard. The two
lists answer different questions and share the `(method, path)` key: the
coverage says where the endpoint ended up, `producer_exclusions` what failed in
the producer. The persistence layer stores these two values under a CHECK
constraint.

## `producer_notes[].kind` { #producer-note-kind }

What a run's producer lost or had to retry on the way to an endpoint's contract,
one note per loss. In `get_run` and the report document's `producer_notes`, beside
`method`, `path`, `subject` (what was lost: the model whose answer was refused, a
rule's id, a transition, an echo, a seed case or one of its values, a keyword and
where it was), `detail` (why) and `from_cache` (`true` when the note was taken
when the contract was inferred, and the contract was served from the cache this
run). An endpoint can have notes and no exclusion: a contract that lost a rule
still ran. `vocabulary.producer_note_kinds` carries each with its label.

| Value | Meaning |
| --- | --- |
| `reasked` | The model's answer failed validation and the model was asked again; `subject` is the model that gave it, `detail` where the answer broke, never what it said. |
| `invalid_rule` | A business rule of the answer could not be read and was left out; `subject` is its id, `<unnamed>` without one. |
| `unknown_field` | A business rule, a seed case's value, or an attack hint names a field the endpoint does not declare and was left out. A seed case's field named with its request zone in front (`body.title`) is read as that field when the zone declares it. A dropped attack hint's `subject` is `attack hint <zone.field>`, and the rest of the contract is adopted. |
| `unbound_bundle` | A transition cites a state-link value nothing in the run binds and was left out. |
| `unfollowable` | A transition the engine cannot follow from the endpoint was left out, or one whose follow-up is an operation, its method and path together, the spec does not declare. |
| `undeclared_echo` | A transition echoes a field the request body does not declare; the echo was left out. |
| `incoherent_keyword` | A schema keyword the field's type does not take was left out of the fused contract. |
| `superseded_by_enum` | A schema keyword an `enum` on the same field already settles was left out of the fused contract. |
| `invalid_seed_case` | A seed case of the answer could not be read, or came past the cap on cases, and was left out; `subject` is its id. |
| `path_parameter` | A seed case's value for a path parameter was left out: the path names a stored resource, and the fuzzer sends its edge ids (zero, negatives, each integer width and one past it) on its own. A case that set only path parameters is dropped without an `empty_seed_case` note: it loses nothing. |
| `empty_seed_case` | A seed case left with no value to send was left out, unless every value it set was a path parameter. |
| `assumed_over_declared` | A schema keyword the model assumed, rather than quoted, gave way to the one the spec declares on the same field; `subject` is the keyword and where it was. |
| `unverified_quote` | A rule the model said the code or the spec states was taken as assumed: it came without a quote, its quote is not in what the model was shown, a keyword's quote is about something else, or the code it quotes matches the rule's pattern against the field transformed (`grounds.downgraded` says which); `subject` is the rule ([Grounding a model's rules](../grounding.md)). |
| `contradicted_by_spec` | A transition was left out because it expects a success status the spec does not declare for its follow-up, while the spec declares another one there (and neither `2XX` nor `default`); `subject` is the transition. |
| `declared_login_unseeded` | An identity's declared login was not sent as an example of the login operation itself, the seed case `declared_login.<label>` every other declared login adds to that operation, its secret fields as references resolved only on the wire ([Secrets a run knows](../../specforge-engine/run-secrets.md#references)). `subject` is `seed case declared_login.<label>`; `detail` says why: the login declares no field the engine takes for a secret (its values would go out in the clear), no operation of the contract is the login's method on its path, or that operation cannot be projected from its schema. A run without a producer notes it too; `method` and `path` are the operation's, or the login's own when the contract has none. |
| `unresolved_rule` | A seed case named, in its `rule`, a business rule no rule of the adopted contract answers to exactly once: none has that id (the model wrote none, or the rule was left out on adoption), or several do. The case is kept, naming no rule; `subject` is `seed case <id>`, `detail` says which ([Grounding a model's rules](../grounding.md#seed-cases)). |
| `contradicted_by_its_rule` | A seed case was left out because the input rule it names decides its values against what it expects: a case expecting acceptance whose values break the rule, or one expecting rejection whose values keep it. A rule that cannot decide on the case's values alone, or a response rule, never contradicts a case; `subject` is `seed case <id>`. |
| `union_refinement_dropped` | What the model gave a field the spec declares as a union of scalar types was dropped, and the spec's union stands unrefined: the type it gave names no single branch of the union (or it gave keywords and no type), or the engine cannot read the union with its keywords on the branch of that type. Only a model's contract is noted; `subject` is where the field is in the contract (`/parameters/query/<name>`, `/body/properties/<name>`), `detail` says which ([Fields of several types](../../specforge-engine/scalar-unions.md)). |

## `endpoints[].unprobed_reason` { #unprobed-reason }

Why the `auth` mode crossed nothing at a targeted endpoint, the `resilience`
mode sent it nothing, or a `stateful` run's exploration never sent it: by design,
for an access precondition the run could not meet, or because the exploration
never reached it. `resilience` reports `required_role_unheld`,
`required_attribute_unheld`, `owner_identity_missing`, `link_target_reserved` and the three `owner_*` reasons;
`auth` reports every access value but `owner_identity_missing`; `stateful` reports
`rule_never_drawn` and the `link_*` reasons, the one most of its draws met, and
none when the run was cut short (`run.truncation` explains it then). In `get_run`
and the report document's `endpoints`; `null` when the endpoint was probed.

| Value | Meaning |
| --- | --- |
| `declared_public` | The access policy is public: there is nothing to cross. |
| `access_undeclared` | The contract declares no access policy. |
| `owner_producer_missing` | Nothing in the run produces the owner's resource or one it depends on. A producer the safety guard held back counts as missing, and needs `allow_side_effects`. |
| `owner_chain_cyclic` | The owner's resource depends on itself through its producers, in every candidate. |
| `owner_resource_unprovisioned` | Every attempt to create the owner's resource failed, or its producer has no payload; the attempts are in the trace. |
| `required_role_unheld` | No declared identity holds any of the required roles. |
| `required_attribute_unheld` | A valid identity holds one of the required roles, but none holding one declares every attribute the policy also requires, and those attributes are ones the contract states. Declare them under `attributes` on an identity holding the role ([Execution modes](../../specforge-engine/execution-modes.md#required-attributes)). |
| `owner_identity_missing` | No valid identity is declared to own the resource, so `resilience` sends the `owner_only` endpoint nothing. |
| `link_target_reserved` | A state link of the endpoint, or of every producer of the owner's resource, writes a bound value into a header the credentials or the transport own, so nothing is sent: `auth` crosses nothing there, and `stateful` cannot send the producer chain of an endpoint consuming it. |
| `link_value_never_produced` | The `stateful` exploration drew the endpoint and, with no value in its sequence, sent its producers before it, but they never returned a value it could use. The producers' requests are in the trace. |
| `rule_never_drawn` | The `stateful` exploration never drew the endpoint, or could never draw arguments for it. |
| `link_producer_missing` | Nothing in the `stateful` run produces a value the endpoint consumes, or one its producers depend on; a producer the safety guard held back, or whose breaker had opened, counts as missing. |
| `link_chain_cyclic` | The producers of a value the endpoint consumes depend on it themselves, in every candidate, so `stateful` has no chain to send before it. |
| `link_producer_cut_off` | The `stateful` run cut the endpoint's producer off, by its breaker or by stopping, before it returned a value. |
| `link_value_other_identity` | The `stateful` exploration drew the endpoint, a read, and its producers returned nothing it could use, while sequences of another identity had produced such a value in earlier passes; a sequence takes only what its own identity produced. |

The seven from `owner_producer_missing` to `link_target_reserved` are access
preconditions the run could not meet; each one makes the run's signal `degraded`
with [`access_preconditions_unmet`](#signal-causes). The `stateful` reasons make
it `degraded` with [`stateful_endpoints_unsent`](#signal-causes). An endpoint that
received any request never carries either of them. Each `stateful` endpoint that
consumes values also says where its draws found them, in `consumer_values`
([run detail](run-detail.md#consumer-values)).

| Reason | Where to look |
| --- | --- |
| `link_value_never_produced` | The requests of the endpoint's producers in the trace: they answered without the value, with a status that does not capture it or a body that leaves it out. |
| `link_producer_missing`, `link_chain_cyclic` | The state links of the contract: no endpoint of the run produces the value, or the producers consume each other. A producer held back by the safety guard needs `allow_side_effects`. |
| `link_producer_cut_off` | The producer's own row: its breaker opened, or the run stopped first. |
| `link_value_other_identity` | The identities: the value was only ever produced under another one. |
| `rule_never_drawn` | Give the exploration more room, a larger `max_examples` or `step_count` ([stateful options](../../specforge-engine/execution-modes.md#options-per-mode)), and check the endpoint's parameters: a rule whose arguments can never be drawn is never sent however long the exploration runs. |

## `endpoints[].tenant_probe_skipped` { #tenant-probe-skipped }

Why `auth` crossed an `authenticated` endpoint whose path names a resource the run
creates without probing it from another tenant, in a run where a valid identity
declares a `tenant`. The endpoint was still crossed by its policy's callers, so
its `unprobed_reason` stays `null` and it counts as probed everywhere else. In
`get_run` and the report document's `endpoints`; `null` when the probe was sent,
on an endpoint that does not qualify, in a run whose identities declare no `tenant`
(or only `all_tenants`), in every other mode, and on one stored before it was kept.
`vocabulary.tenant_probe_skips` carries each with its label
([Tenant isolation](../../specforge-engine/tenant-isolation.md#skipped)).

| Value | Label | Meaning |
| --- | --- | --- |
| `no_tenant_pair` | No identity of another tenant | No valid identity of another tenant shares a `role` with one that could create the resource, an identity acting in every tenant counting as of none. Declare one in the identities file. |
| `resource_unprovisioned` | Resource not created | Such a pair exists, but the resource could not be created (its producer failed or was refused), so nothing was sent for it from another tenant; the attempts are in the trace. |

## `run.signal_causes` { #signal-causes }

Why a run's `signal` is `degraded`, in the order they render. In `get_run` and
the report document's `run`, beside `signal` (`clean` or `degraded`); `[]` when
the signal is not `degraded`. `vocabulary.signal_causes` lists each value with its
label, in this order, short enough for a verdict line, and its `remedy`, one
sentence on the next thing to do about it, so a client labels a cause and says what
to do without a table of its own ([vocabulary](handshake.md#vocabulary)).

| Value | Label | Meaning |
| --- | --- | --- |
| `no_responses` | No request reached the target | No request reached the target: every attempt was an availability, timeout or unsendable-request failure. |
| `requests_unanswered` | Some requests went unanswered | Some requests reached the target, but an endpoint left at least three of its requests, and at least 5 % of them, with a timeout or an availability failure, so what the run says of that endpoint rests on the rest. `metrics.by_category` and the endpoint's `by_category` count them. Never raised beside `no_responses`. |
| `credentials_refused` | Some endpoints refused every request's credentials | One or more targeted endpoints that require authentication got at least one response, and every response was a `401` or a `403`: the run's credentials opened nothing there, as when the target no longer accepts the identities' tokens, so the run verified nothing behind that endpoint's access check. The endpoint's [`requests_refused`](run-detail.md#requests-refused) counts them. An endpoint without a response does not raise it; an `auth` run, which crosses each endpoint with the identities its access policy should refuse, never raises it; nor does a run stored before `requests_refused` was kept. |
| `identities_retired` | Some identities lost their credentials mid-run | One or more identities lost their credentials mid-run and were retired: the run sent nothing more under them, so what they were left to verify went unverified. [`run.identities`](#run-identities) names each one, its `retired` is `true`, and its `suspect` the operation after which the credential died. Raised in every mode, `auth` included; an identity whose session the run renewed and kept does not raise it. |
| `endpoints_excluded` | Some endpoints were excluded | One or more declared endpoints were excluded from this run. |
| `contracts_unproduced` | Some endpoints ran without rules | One or more endpoints of a run with a producer are in `producer_exclusions`, whatever their `disposition`: the producer left them without a contract, so they ran on their schema alone or were withheld. An endpoint the static analysis could not trace counts too. |
| `withheld_by_safety_guard` | Held back by the safety guard | The safety guard held back one or more targeted endpoints, so they were never probed: a declared risk flag, `assumed_write` (an unsafe method no producer judged a write for), or `skipped_by_project` (an operation the project asked to skip). |
| `access_policy_undeclared` | Some endpoints declare no access policy | One or more targeted endpoints declare no access policy, so the `auth` run verified nothing there. |
| `access_preconditions_unmet` | Some access checks could not be set up | One or more targeted endpoints had an access policy the run could not cross: no producer, no role holder, no owner, no resource it could create, or a state link into a reserved header; each one's [`unprobed_reason`](#unprobed-reason) says which. |
| `stateful_endpoints_unsent` | Some endpoints were never sent in a flow | One or more targeted endpoints were never sent by a `stateful` run: no producer returned a value they consume, none exists, it was cut off, only another identity holds one, or the exploration never drew them or their arguments; each one's [`unprobed_reason`](#unprobed-reason) says which. Those endpoints do not count toward `endpoints_unreached`. |
| `run_cancelled` | Cancelled before every endpoint was reached | The run was cancelled before it reached every targeted endpoint. |
| `run_truncated` | The run was cut short | The run's `run.status` is `truncated`: it was cut short before its plan was exhausted, even when every targeted endpoint received requests. `run.truncation` says why. It can stand beside `endpoints_unreached`. |
| `endpoints_unreached` | Some endpoints were never reached | One or more targeted endpoints never received a request. |
| `load_unjudged` | Some load profiles judged no step | One or more endpoints' load profiles judged no step: every `degraded` is `null`, because the baseline or every step was measured on no samples. |

Each cause's `remedy`, as `vocabulary.signal_causes` carries it:

| Value | Remedy |
| --- | --- |
| `no_responses` | Check that the target is up and that the run's base URL points at it, then run again. |
| `requests_unanswered` | Raise the request timeout or lower the concurrency, then run again. |
| `credentials_refused` | Give the run identities whose credentials the target accepts, then run again. |
| `identities_retired` | Declare how each retired identity logs in so the run renews its session, or mark the operation the run suspects of ending it so it runs last, then run again. |
| `endpoints_excluded` | Read why each endpoint was excluded, fix what that names in the spec, then run again. |
| `contracts_unproduced` | Read why the producer left each endpoint without rules, fix what that names, then run again. |
| `withheld_by_safety_guard` | Set allow_side_effects, against a target that may be written to, to send what a risk held back; to send an operation the project asked to skip, change its entry under sessions.operations. |
| `access_policy_undeclared` | Declare who may call those endpoints, then run the auth mode again. |
| `access_preconditions_unmet` | Read each endpoint's unprobed reason and give the run what it names, such as an identity holding the role. |
| `stateful_endpoints_unsent` | Read each endpoint's unprobed reason and give the stateful run what it names, such as more examples per endpoint. |
| `run_cancelled` | Run again and let it finish to cover every targeted endpoint. |
| `run_truncated` | Read why the run was cut short, raise its deadline or fix what that names, then run again. |
| `endpoints_unreached` | Run again with a longer deadline, or target fewer endpoints, so each one is reached. |
| `load_unjudged` | Check that the target answers under load, then run the load profiles again. |

The signal and its causes are derived from the run's facts, both for the report
a run answers with and when a stored run is read, so the persistence layer
keeps no column for them.

## `run.identities` { #run-identities }

What each valid identity's credential went through over the run, one entry per
identity the run checked before its first request, in the order the identities
file declares them ([Identities and sessions](../../specforge-engine/sessions.md)).
In the report document's `run` and in `get_run`'s `identities`. `[]` for a
replay, which checks nothing, for a run without valid identities, and for a run
stored before identities were kept. No credential value ever comes back: an
endpoint is named by its `method` and `path`, never by the URL or the headers it
was sent with.

| Field | What it says |
| --- | --- |
| `label` | The identity's label. |
| `standing` | What the check before the run found ([below](#identity-standing)). |
| `unchecked_reason` | Why the credential went into the run unchecked ([below](#unchecked-reason)); `null` when `standing` is `accepted`. |
| `witness` | `{method, path}`: the request the run re-sends to tell whether the credential still works, as it stood at the end, the check's or one learned from a read answered `2xx`; `null` without one. |
| `retired` | `true` when the target stopped accepting the credential mid-run, even on its witness, and the run went on without the identity, as `credential_lost` announced. |
| `suspect` | `{method, path, identity, marked}`: the operation suspected of ending its session, and the identity that sent it. Among the writes that succeeded before the credential died, the latest by any identity to an operation the run takes for a session ending, else the latest under that identity, else the latest under any identity; `marked` is `true` when it was already known to end the session it is sent under. `null` when the identity was not retired or no write is suspected. |
| `renewals` | How many times the run renewed the identity's session: it declared a login and the run logged it in again when its credential died. |
| `session_requests` | The requests the run sent under the identity to check its credential, before the run and while it ran; never part of `metrics.total_requests`. |

```json
"identities":[{"label":"reader","standing":"accepted","unchecked_reason":null,
  "witness":{"method":"GET","path":"/session/me"},"retired":true,
  "suspect":{"method":"POST","path":"/session/logout","identity":"reader","marked":true},
  "renewals":0,"session_requests":2}]
```

### `run.identities[].standing` { #identity-standing }

Whether the target was seen to know an identity's credential before the run.
`vocabulary.identity_standings` carries each with its label.

| Value | Label | Meaning |
| --- | --- | --- |
| `accepted` | Accepted | The target answered the credential's check with a success, or with a `403` that shows it knows the caller. |
| `unchecked` | Unchecked | The credential went into the run without being seen to work; `unchecked_reason` says why. |

### `run.identities[].unchecked_reason` { #unchecked-reason }

Why an identity's credential went into the run unchecked.
`vocabulary.unchecked_reasons` carries each with its label.

| Value | Label | Meaning |
| --- | --- | --- |
| `no_witness` | No request to check it on | No endpoint of the run could check it: none is a read that requires authentication and takes no input, or every one tried answered something that proves nothing. |
| `no_credentials` | No credentials | The identity sends no credential to check. |
| `target_unanswered` | Target did not answer | The target did not answer the check. |

A credential every request tried refused with `401` never goes in: the run is
refused [`IDENTITY_REJECTED`](errors.md#identity-rejected).

## `credential_lost.outcome` { #credential-outcome }

What became of an identity whose credential died mid-run, in the
[`credential_lost`](events.md#the-event-catalog) event.
`vocabulary.credential_outcomes` carries each with its label.

| Value | Label | Meaning |
| --- | --- | --- |
| `retired` | Retired | The run goes on without the identity; once no identity is left it stops exploring with a `credentials_lost` cut. |
| `renewed` | Renewed | The identity declared a login, the run logged it in again, and it goes on with the credential it renewed. |

## `endpoints[].ends_session` { #ends-session }

Whether the run took the endpoint as an operation that ends the caller's session
(a logout, a token revocation, a password change), what it did with it and who
said so ([Operations that end the session](../../specforge-engine/session-endings.md)).
In `get_run` and the report document's `endpoints`: `{disposition, source}`, on
the entry of every endpoint of the run, probed, held back or never reached. `null`
when nobody said the endpoint ends the session, and for a run stored before it was
kept. A detection a project disagrees with is corrected with the
[`sessions.operations`](../configuration.md#the-options) option, which turns its
`source` into `user`.

`disposition`, what the run did with it; `vocabulary.session_dispositions` carries
each with its label:

| Value | Label | Meaning |
| --- | --- | --- |
| `last` | Runs last | The endpoint ends the session and runs after the endpoints that keep it: in a final round of its own in `stateless` and `performance`, last in `auth` and `resilience`, and in final passes of its own, with a budget of their own, in `stateful`. A `stateless`, `performance` or `stateful` run checks its identities again before that round and before confirming it. A run without an identity that sends a credential keeps the endpoint in its usual place. What the model or the names say, unless the project says otherwise. |
| `skip` | Skipped | The endpoint ends the session and the project asked for it to be left unsent: the safety guard holds it back in every mode but `replay`, `allow_side_effects` or not, its `held_back_by` [`skipped_by_project`](#hold-reason). |
| `keep` | Kept | The project said the endpoint does not end the session after all: it is sent like any other. |

`source`, who said it; `vocabulary.session_ending_sources` carries each with its
label:

| Value | Label | Meaning |
| --- | --- | --- |
| `user` | Declared by you | The project declared it, under `sessions.operations`. |
| `model` | Read from the code | The producer read it from the code. |
| `assumed` | Assumed from its name | The core assumed it from the operation's name, with nothing else saying so. |

## `endpoints[].held_back_by` { #hold-reason }

Why the safety guard kept an endpoint, or a transition to one, from being sent.
`vocabulary.hold_reasons` carries each with its label, and each mode's
[`holds_back`](fuzz-options.md#holds-back) lists the ones it applies.

| Value | Label | Held in | Sent by |
| --- | --- | --- | --- |
| `external_side_effects` | External side effects | every mode but `replay` | `allow_side_effects` |
| `skipped_by_project` | Skipped by the project | every mode but `replay` | `sessions.operations`: only the project sends an operation it asked to skip, one whose [`ends_session.disposition`](#ends-session) is `skip` |
| `write_operation` | Write operation | `performance`, `resilience` | `allow_side_effects` |
| `assumed_write` | Assumed write | `performance`, `resilience` | `allow_side_effects`, or a producer whose contract judges the endpoint no write |
| `unsafe_method_outside_run` | Unsafe method outside the run | `stateful`, a transition to an endpoint outside the run | `allow_side_effects` |

## `endpoints[].load_profile[].degraded` { #load-step-degraded }

`true` or `false` when the step was judged; `null` when the step or its baseline
(the ladder's first step) was measured on no samples, so it is unmeasured rather
than healthy. A ladder with no step judged makes the run's signal `degraded` with
[`load_unjudged`](#signal-causes).

## `contract_usage.items[].kind` { #contract-item-kind }

Which part of a producer's contract an item of an endpoint's
[`contract_usage`](run-detail.md#contract-usage) is.
`vocabulary.contract_item_kinds` carries each with its label and summary.

| Value | Meaning |
| --- | --- |
| `rule_case` | One side of an input rule: its simplest breaking case (`detail` `breaking`) or its simplest keeping one (`keeping`). |
| `response_rule` | A rule every response of the endpoint is judged by. |
| `inferred_keyword` | A schema keyword the contract infers for a field, sent as a value only it forbids. |
| `seed_case` | A whole request the contract gives, to send as given. |
| `field_seed` | One value a field's `default` or `examples` give. |
| `transition` | A follow-up whose answer a change of state promises. |
| `access` | The endpoint's access policy, crossed with every declared identity. |

## `contract_usage.items[].unexercised.reason` { #unexercised-reason }

Why the run left an item unexercised, listed in order of precedence: an item
takes the first that applies. `detail` says what the reason leaves open (the
identities refused, the hold, the cap, the side, the field, why no witness was
found). `vocabulary.unexercised_reasons` carries each with its label and a summary
in plain words.

| Value | Meaning |
| --- | --- |
| `denied_to_every_identity` | It was sent, and every answer refused the credentials: a `401` or `403` of an endpoint that requires authentication. A public endpoint's `401` or `403` is an answer, and the item counts as exercised. |
| `held_back` | The safety guard held its endpoint, or its transition's follow-up, back. |
| `endpoint_unprobed` | The mode sent nothing at its endpoint; the endpoint's `unprobed_reason` says why. |
| `cut_by_cap` | The cap on what a contract sends as given left it out. |
| `no_constructor` | No case can be built for a rule of its shape. |
| `case_not_found` | The search found no case giving its rule the verdict its side wants. |
| `witness_not_found` | No value only its inferred keyword forbids was found. |
| `field_undeclared` | It names a field the endpoint declares nowhere. |
| `wrong_type` | Its value is not of its field's declared type. |
| `no_place_for_field` | No valid draw of its zone holds a place for its field. |
| `sent_as_another_item` | Its request was the very one another item, or the simplest request, already sent. |
| `never_judged` | No response decided its promise. |
| `never_triggered` | No answer of its endpoint brought its transition into force. |
| `mode_does_not_send_as_given` | The mode does not send its kind of item as given. |
| `deadline_exceeded` | Its endpoint's deadline ran out before it was sent. |
| `run_stopped` | The run, or its endpoint, was cut before it was sent. |
| `phase_unsendable` | Its phase drew no candidate, so the pass sending it was skipped. |

### What a detail is read from { #unexercised-detail }

Where `unexercised.detail` is a closed value, a client reads its label from the
list that holds it. Any other `detail` is text for a person, or `null`.

| `reason` | `detail` is a value of |
| --- | --- |
| `witness_not_found`, `never_judged` | `vocabulary.unexercised_details`, looked up by the pair (`reason`, `value`) |
| `held_back` | `vocabulary.hold_reasons` |
| `run_stopped` | `vocabulary.truncation_reasons` |
| `endpoint_unprobed` | `vocabulary.unprobed_reasons` |
| `mode_does_not_send_as_given` | a `fuzz_options.modes[].name` |
| `phase_unsendable` | a `fuzz_options.phases[].value` |

`vocabulary.unexercised_details` lists `{reason, value, label, summary}`. The pair
is the key because the same token can mean different things under two reasons; a
pair a client does not know reads as the raw token.

| `reason` | `value` | Label | Summary |
| --- | --- | --- | --- |
| `witness_not_found` | `search_budget_spent` | The search ran out of time | The pass's time for searching a witness was spent before one was found. |
| `witness_not_found` | `spec_shapes_the_text` | The spec's format or pattern shapes the text | No text past the keyword's length bound keeps to the format or pattern the spec gives the field. |
| `witness_not_found` | `no_backdrop` | No valid request has a place for the field | No valid request to the endpoint holds a place to set the field's witness in. |
| `witness_not_found` | `no_value` | No value the spec takes breaks it alone | Every value that breaks the keyword also breaks another part of the spec. |
| `never_judged` | `undecided` | Judged, never decided | Responses were judged against the rule, and none of them decided it. |
| `never_judged` | `no_response` | No response judged it | No response the run got was judged against the rule. |

## `contract_usage.items[].unjudged_because` { #unjudged-reason }

Why a seed case was sent without being judged against an outcome, listed in order
of precedence: a case takes the first that applies. The item still counts as
exercised when it was answered, and its `judged_against_expects` is `false`.
`vocabulary.unjudged_reasons` carries each with its label and a summary in plain
words.

| Value | Meaning |
| --- | --- |
| `no_expectation` | It expects no outcome: it is sent and left to the other oracles. |
| `value_left_out` | One of its values could not be sent: declared nowhere, of another type than its field's, or with no place to land. |
| `forbidden_acceptance` | It expects acceptance of a value its field's contract forbids. |
## `strategy` { #strategy }

Which family of values a run generates, and which extra checks judge the
answers. The `strategy` parameter of `fuzz`, `run_pipeline` and
`estimate_inference` takes one of these values, the `started` event of a run
carries the one it runs with, and an analysis carries it as `strategy` in
`list_analyses`, `get_analysis`, `get_run`'s `analysis` and the report document's
`analysis`. Any other value, `hacker` included, is refused `INVALID_PARAMS`.

| Value | Meaning |
| --- | --- |
| `default` | Schema-only generation. |
| `security` | Generation widened toward adversarial values. |
| `conformance` | Schema-only generation that also flags response fields the contract does not declare. |
| `smoke` | A short run of valid requests only. |
| `exposure` | Writes the fields the contract marks read-only and probes mass assignment. |

An analysis also carries `examples_per_endpoint`: the count the run asked of each
endpoint, `null` when its runner honors no count or for an analysis stored before
it was recorded ([Examples per endpoint](fuzz-options.md#examples-per-endpoint)). Beside it, `preset` names the preset the run was one of and `options` the
options it used ([what a run keeps](presets.md#run-options)).

## `fuzz_options.effects[].changes` { #changes }

What a strategy changes against `default` in one runner variant under one
producer ([the effects matrix](fuzz-options.md#effects)), listed in this order;
`[]` means nothing.

| Value | When |
| --- | --- |
| `payloads` | The runner draws from the plan, and the strategy's phases restricted to what it takes differ from `default`'s (with their shares, when it takes every planned phase), or its attack families, its contract type or whether it omits read-only fields differ. |
| `oracles` | The strategy turns on oracles `default` does not, and the runner judges with them. |
| `examples` | The examples the run would ask of each endpoint differ from `default`'s, after the runner's own cap; never for a runner that honors no count. |
| `llm_profile` | The producer is `inference` and the strategy's LLM profile differs from `default`'s. |
| `field_hints` | The producer is `fixture` or `inference`, the runner draws from the plan, and the strategy promotes the fields its contracts hint at where `default` does not. |

`fuzz_options.changes` carries each value with its label.

## `oracle_need` { #oracle-need }

What a response must come with before an invariant can be judged on it
([what a run can find](fuzz-options.md#what-a-run-can-find)), listed in this order,
each with its label in `vocabulary.oracle_needs`. `contract`, `chaos_expectation`,
`access_expectation` and `admitted_caller` are met by the runner and never appear
in a variant's `invariants_when`.

| Value | Label | Met when |
| --- | --- | --- |
| `contract` | Declared contract | The runner judges the response against the endpoint's declared responses and field schemas. |
| `semantic_properties` | Business rules | A producer declared business rules for the endpoint. |
| `opt_in` | Opted-in check | The strategy names an optional oracle. |
| `poisoned_field` | Poisoned field | The strategy plans a phase that poisons one field per request, within its declared schema or outside it. No variant has a row for it: what it lets an oracle find, each variant that meets it reports anyway. |
| `out_of_schema_field` | Field sent outside its schema | The strategy plans a phase that can send a declared field outside its schema: `boundary` (a length one past a bound), `invalid` or `mutation`, or `attack` allowing a family a field is attacked with by its type alone (`injection`, `xss`, `path_traversal`, `input_validation`, `information_disclosure`, `business_logic` or `resource_abuse`). |
| `rule_witness` | Witness of an inferred rule | A producer infers a rule the spec does not declare, so the run's valid requests include one whose field breaks only that rule. |
| `seed_case_expectation` | Seed case with an expected outcome | A producer offers a seed case that says whether the server should reject or accept it, so the run's valid requests include that case, judged when every one of its values was sent. |
| `attack_phase` | Attack payloads | The strategy plans the `attack` phase. |
| `reflecting_attack` | Attack payloads a page can reflect | The strategy plans the `attack` phase and allows a family a page can reflect: `xss`, `injection` or `sql_injection`. |
| `chaos_expectation` | Chaos expectation | The runner knows what the chaos attack behind the response tolerates. |
| `access_expectation` | Access expectation | The runner knows which caller the endpoint's access policy admits. |
| `admitted_caller` | Admitted caller | The runner sends as a caller the endpoint admits, so no access violation names a 2xx first; `auth` sends only callers the policy refuses. |
| `latency_sla` | Latency SLA | The run sets `load.latency_sla_ms`. |

## Attack families { #attack-family }

The family of payload a poisoned request carried, in a finding's
`request.attack_family` and an endpoint's `by_attack_family`, and the families a
strategy's `attack_families` allows. `vocabulary.attack_families` lists each with
its label and a one-sentence summary of the payloads it sends, in this order.

| Value | Label |
| --- | --- |
| `injection` | Injection payloads |
| `ssrf_filesystem` | SSRF and local file payloads |
| `auth_bypass` | Auth bypass payloads |
| `input_validation` | Input validation payloads |
| `deserialization` | Deserialization payloads |
| `information_disclosure` | Information disclosure payloads |
| `resource_abuse` | Resource abuse payloads |
| `business_logic` | Business logic payloads |
| `headers_cookie` | Header and cookie payloads |
| `parser_compatibility` | Parser compatibility payloads |
| `path_traversal` | Path traversal payloads |
| `xss` | XSS payloads |
| `sql_injection` | SQL injection payloads |

`injection` and `sql_injection` draw from one pool of payloads, and their
summaries say so alike.

## Finding states { #finding-state }

The state a finding is reported in: `state` on each finding of `get_run` and
`get_finding`, and on the [`finding` event](events.md#the-event-catalog), which
announces only the first two. `vocabulary.finding_states` lists each with its
label, in this order.

| Value | Label | Meaning |
| --- | --- | --- |
| `confirmed` | Confirmed | It reproduced and its control vouched for it: a defect, in the report's `defects`. |
| `llm_suspicion` | LLM suspicion | It reproduced like a confirmed one, but against a rule only the model assumed (its `grounds.basis` is `assumed`): in `llm_suspicions`, never counted as a defect nor in the signal ([LLM suspicions](run-detail.md#llm-suspicions)). |
| `flaky` | Flaky | Shrinking could not reproduce it a second time; the report document's `resend` shows what that re-send got back ([Run detail](run-detail.md#resend)). |
| `unverified` | Unverified | It was never retried ([`untried`](#untried-reason) says why), its control could not judge it, or its re-send was refused a permission its own request had; in `auth`, a caller of another tenant its controls neither refuted nor confirmed ([Tenant isolation](../../specforge-engine/tenant-isolation.md#controls)). |
| `refuted` | Refuted | Its control request showed the same signal, so the input was not the cause. |

### `unconfirmed_findings[].untried` { #untried-reason }

Why an `unverified` entry of the report document's `unconfirmed_findings` was not
retried, when nothing else it carries says so: set only on an entry with neither
`control` nor `resend`, `null` on every other entry and on one stored before it was
kept. Its `summary` ends with the phrase beside the value; one stored before it was
kept says only that it was not retried. `get_run` and `get_finding` do not carry
the field: their `summary` says it. `vocabulary.untried_reasons` carries each with
its label.

| Value | Label | Meaning, and the phrase the summary ends with |
| --- | --- | --- |
| `attempts_spent` | Group tries spent | Other members of its group were retried and none reproduced it; the group used its tries before reaching it. *"not retried, since its group had already used its tries"* |
| `run_stopped` | Run stopped | The run was cancelled, or its target went down, before it was retried. *"the run stopped before retrying it"* |
| `engine_failed` | Engine failure | The engine failed at its endpoint before it was retried. *"the engine failed at its endpoint before retrying it"* |
| `identity_retired` | Session lost | The identity it was found under lost its session first. *"its identity lost its session before it could be retried"* |
| `no_control` | No control possible | No control request could be sent to judge it: in `auth`, a caller of another tenant reaching a resource the run could not control, or a write. *"no control request could be sent to judge it"*, or *"a write takes no control"* |
| `sequence_unbacked` | Sequence not re-sendable | In `stateful`, no step re-sent before one of its steps gave back a value that step needs. *"its sequence could not be re-sent, since no earlier step gave back a value it needs"* |
| `observed_only` | Observed only | Its mode reports it as observed and never retries it: in `auth`, a finding other than an access breach or a crash. *"this mode reports it without retrying it"* |
| `target_down_again` | Target down again | In `stateless` and `performance`, it was re-sent once the target the run went down on answered again, and the target was down right after. *"the target went down again on its re-send"* ([Findings](../../specforge-engine/findings.md#target-down)) |

A `stateful` finding whose re-send the run held back (it was cancelled, the
endpoint's breaker opened or the identity was retired) has `untried` `null`, and
its `summary` says only that it was not retried.

## `category` { #category }

The kind of defect a finding reports. In each entry of the report document's
`defects` and `unconfirmed_findings`, in `get_run`'s and `get_finding`'s findings,
and in the [`finding` event](events.md#the-event-catalog). Fixed per invariant by
the engine's [registry](../../specforge-engine/findings.md#taxonomy) and derived
when the finding is read, so a run stored before reads back classified as the
registry says today; `null` only when the core runs without the engine.
`vocabulary.categories` lists each as `{value, label, summary}`, in the engine's
declaration order, the order of this table; `summary` is one sentence on the
kind of defect it holds.

| Value | Label | Meaning |
| --- | --- | --- |
| `crash` | Crash | The API failed: a 5xx, or a broken request it did not reject cleanly. |
| `contract_hygiene` | Contract hygiene | The API and its contract disagree: status, Content-Type, schema, validation, or a response field the contract does not declare. |
| `security` | Security | The API leaked, accepted or reflected what it should not, or an input stalled it. |
| `access` | Access | A caller reached what its access policy forbids. |
| `business_rule` | Business rule | A rule the contract declares, or a state transition, did not hold. |
| `performance` | Performance | A clean response was too slow, or slowed down under load. |

## `severity` { #severity }

How serious a finding is, beside `category` and wherever it is. Listed from the
most severe; the report's `defects` and `unconfirmed_findings` sort by it first,
then by the invariant's place in the engine's registry. `null` only without the
engine, and then neither orders anything. `vocabulary.severities` lists each as
`{value, label, summary}`, most severe first; `summary` is one sentence on the
defects it holds.

| Value | Label | Meaning |
| --- | --- | --- |
| `critical` | Critical | An access boundary was crossed. |
| `high` | High | A server error, a broken business rule or state transition, sensitive data exposed or a privileged field accepted. |
| `medium` | Medium | Internal details leaked, input reflected or stalling the API, invalid input accepted, a response off its schema, a latency defect, a malformed request handled badly. |
| `low` | Low | A valid request rejected, a Content-Type off its contract, or a response field the contract does not declare. |
| `info` | Info | A status the contract does not declare. |

## `observation.location.scope` { #location-scope }

Where in the exchange the value a finding observed lives, which fixes how
`observation.location.path` reads. In each finding's `observation`; `location` is
`null` when the observation names no place. What each invariant observes is in
[the observation](../../specforge-engine/findings.md#observation).

| Value | `path` is |
| --- | --- |
| `request_field` | `<zone>.<dotted.path>` of a request field, spelled as a rule id (`body.user.email`) |
| `response_body` | An RFC 6901 pointer into the response body; `""` is the whole body |
| `response_header` | The lower-case name of a response header |
| `load_step` | The concurrency of the load step |
| `caller` | The label of the identity that sent the request |
| `follow_up` | `<METHOD> <path>` of the follow-up request |

## Replay verdicts { #replay-verdicts }

A replay rules each request the recorded run saw violate an invariant
(`replay.verdicts`) and each defect the recorded run confirmed
(`replay.defect_verdicts`), with the same three values:

| Value | A recorded request is... | A recorded defect is... |
| --- | --- | --- |
| `present` | reproduced, or still violating an invariant | `present` when a recorded request at its method, path and status is |
| `possibly_resolved` | changed, the recorded run kept there a finding the replay's contract-free oracles can observe, and a witness stands before it (below) | `possibly_resolved` only when every such request is, and the replay can observe its invariant |
| `inconclusive` | anything else; [`inconclusive_reason`](#inconclusive-reason) says why | anything else, also when no recorded request matches it; [`inconclusive_reason`](#inconclusive-reason) says why |

`replay.judged` counts the defect verdicts under the replay's `oracle_scope`;
`present`, `possibly_resolved` and `inconclusive` sum to `recorded_defects`, which
counts the recorded run's confirmed findings, one per phase a defect was confirmed
in, not distinct defects. Each
entry of `replay.defect_verdicts` names the confirmed finding it rules on in
`finding_id`. A defect of an invariant the replay cannot observe (a response
schema, a declared rule, a timeout on the whole request, ...) is `inconclusive`,
never resolved ([ADR-154](../adr/core.md#adr-154)). The run of a replay keeps
`judged` and `defect_verdicts`; `get_run` reads them back
([A stored replay's verdicts](run-detail.md#replay)).

**A changed answer resolves nothing on its own.** An analysis-wide `replay` sends
no [witnesses](finding-replay.md#what-it-sends) of its own: its witnesses are the
requests it recorded. A recorded request on a defect reads `possibly_resolved` only
behind a witness, an earlier request of the same replay that:

- was not a finding when recorded, and got a success (2xx) then;
- was sent by the same identity, on any endpoint, or both were sent without one;
- answered, in the replay, as it was recorded.

Without one the request is `inconclusive`, and so is the defect recorded there. A
trace whose every request was a finding has no witness, so nothing in it reads
resolved; neither does a witness of another identity, one recorded after the
defect, one that diverged, or one a truncated replay never sent.

**Refused credentials resolve nothing either.** A request recorded with credentials
(an identity, the configuration's headers or the URL's userinfo), not refused for
them then, that the replay gets a `401` or `403` for, is `inconclusive` whatever
witness stood before it: a witness may be a public endpoint that never proves the
credentials. A request recorded without credentials and answered `401` or `403` is
judged as any other answer. When the replay reads `inconclusive` where a defect
seemed fixed, replay the finding itself with `replay_finding`, which sends its own
witnesses and says why it [could not tell](#inconclusive-reason).

These rules hold for replays made by a core speaking protocol `0.2.2` or later; a
replay stored before keeps the verdicts it recorded. A finding's replay
(`replay_finding`) starts from the same engine verdict on its one request and then
earns, or loses, `possibly_resolved` ([Finding replay verdicts](finding-replay.md#verdict)).

## `inconclusive_reason` { #inconclusive-reason }

Why a replay could not tell whether the defect is still there; `null` unless
`verdict` is `inconclusive`. Both kinds of replay give it:

- **A finding's replay**, in `replay_finding`'s answer and `verify_finding_fix`'s
  `replay`, beside `verdict`; also `null` for a replay cancelled before its request
  was sent. It gives one of seven reasons, every value below but `not_sent` and
  `reduced_fidelity`; what to do for each is on
  [Finding replay verdicts](finding-replay.md#verdict).
- **An analysis's replay**, beside each `verdict` of the `replay` answer's
  `replay.verdicts` and `replay.defect_verdicts`, and of `get_run`'s
  `replay.defect_verdicts`, where the store keeps it
  ([A stored replay's verdicts](run-detail.md#replay)). A recorded request that
  reads neither `present` nor `possibly_resolved` is checked for `not_sent`,
  `no_answer`, `credentials_refused`, `reduced_fidelity`, `unwitnessed` and
  `not_observable_without_contract`, in that order. A recorded defect whose
  invariant the replay cannot observe is `not_observable_without_contract`;
  otherwise, when it is `inconclusive`, it takes the reason checked first among
  those of its requests, and `not_sent` when the trace held none where it was
  recorded ([ADR-234](../adr/core.md#adr-234)).

The values, in the order they are checked:

| Value | Meaning |
| --- | --- |
| `state_not_rebuilt` | A step of a `stateful` finding's sequence needed a value no step sent before it returned (a producer that answered without it, rotated or not), so the finding's request was not sent: the server's state may no longer let it be built; rebuild the target and replay again. `failed_step` names the last step sent. |
| `not_sent` | An analysis's replay stopped before it sent the recorded request again (the target went down, or the replay was cut), or its trace held no request where the defect was recorded. Bring the target up, or lift what cut the replay, and replay again. |
| `no_answer` | The server did not answer the finding's request (down, timed out, connection dropped), or no witness answered and the request was not sent. |
| `stale_target` | The server answered with the code from before a fix applied over the finding's handler files (`stale_reason` or `stale_target` set). |
| `credentials_refused` | The request, recorded with credentials, now gets a `401` or `403`, and no witness proved the credentials still pass. |
| `witness_diverged` | A witness no longer answers as recorded: the server's data, or the credentials, are not the ones the finding was recorded against. |
| `reduced_fidelity` | In an analysis's replay, a recorded request that was no finding no longer answers as recorded (`fidelity` `reduced`): the server is not the one the defect was recorded against. Restore its data, or record a new run against the current one. |
| `unwitnessed` | The server answered otherwise, but the trace held no witness to vouch that it still answers as recorded. |
| `not_observable_without_contract` | The server answered otherwise, but the finding's invariant can only be judged against a contract the replay does not check. |

```json
"defect_verdicts":[{"finding_id":41,"method":"POST","path":"/transfers","status_code":500,
  "invariant_violated":"not_a_server_error","rule_id":null,"identity_label":"alice",
  "verdict":"inconclusive","inconclusive_reason":"credentials_refused"}]
```

## `replay_alone.reason` { #replay-alone-reason }

Why `replay_finding`, and so `verify_finding_fix`, cannot send a finding's request
alone. On every finding, in `get_run` and `get_finding`, as
`replay_alone: {possible, reason}`; `reason` is `null` when `possible` is `true`.
The reasons are checked in this order and the first that holds is the one given:
the one `replay_finding` refuses the finding with, `REPLAY_NOT_REPRODUCIBLE`, whose
`data.reason` names it. What
`possible: true` does not promise is on
[Run detail](run-detail.md#replay-alone).

| Value | Meaning |
| --- | --- |
| `stateful` | The finding, or the analysis it was recorded in, needed prior requests to build its state, and it was recorded without the steps of its minimal sequence: replay its analysis instead. Every finding of a `stateful` analysis reads it, an unconfirmed one too, except a confirmed finding stored from protocol `0.2.6` on whose every step reached the wire, which [replays through its sequence](finding-replay.md#stateful). |
| `refuted` | Its control request showed it is not a defect, so it has no request to replay alone. |
| `trace_pruned` | Retention pruned its analysis's recorded trace. |
| `not_in_trace` | Its analysis's recorded trace does not hold the request it was reported from. |

## Comparison caveats { #caveats }

In `compare_runs`, each entry of `caveats` says why two runs' defect sets are
not directly comparable. `side` says whether it concerns the `before` run, the
`after` run or the `pair`; `detail` is free text for a person, or `null`.
Branch on `reason`, show `detail`. `comparable` is `true` only when `caveats` is
empty, the `replay` caveat included: a comparison against a replay is never
`comparable`.

| Value | Side | Meaning |
| --- | --- | --- |
| `truncated`, `aborted`, `cancelled`, `safety_breached`, `reduced_fidelity`, `unknown_status` | `before` / `after` | That run's [`comparability`](#comparability). |
| `engine_version_differs` | `pair` | The two analyses ran on different engine versions. |
| `engine_version_unknown` | `pair` | Neither analysis recorded its engine version, so they cannot be assumed equal. |
| `spec_differs` | `pair` | The analyses were generated against different spec revisions. |
| `execution_mode_differs` | `pair` | The analyses were generated in different execution modes. |
| `oracle_scope_differs` | `pair` | Different oracles judged the two runs. |
| `strategy_differs` | `pair` | The analyses ran different [strategies](#strategy), so one may have judged with oracles or drawn values the other never did. |
| `examples_differs` | `pair` | The analyses asked a different number of examples of each endpoint; silent when either recorded none. |
| `grounds_changed` | `pair` | The same finding reads as a defect in one run and as an LLM suspicion in the other: the rule it cites rests on a quote verified in one run and not in the other; `detail` says how many findings. |
| `contract_extra_differs` | `pair` | A producer's contract added a different number of examples (`budget_by_phase[].extra` summed) on an endpoint both runs exercised; `detail` says on how many of them. A defect a contract's value found may be missing from the other run without being fixed. |
| `scope_differs` | `pair` | The runs exercised different endpoints; `detail` says how many of the first run's the second exercised and, when it covered more, how many the first did not. |
| `replay` | `after` | The later run is a replay: it records verdicts per recorded request, not crashes. |
| `replay_report_not_indexed` | `after` | The replay's report was never recorded. |
| `replay_report_missing` | `after` | The replay's report is missing from disk. |
| `replay_report_corrupt` | `after` | The replay's stored report fails its integrity check. |
| `replay_report_unreadable` | `after` | The replay's report file cannot be opened. |
| `replay_report_undecodable` | `after` | The replay's report carries no verdicts this build can decode. |

Against a replay whose verdicts are stored whole, the verdicts are read from the
store, as `get_run`'s [`replay`](run-detail.md#replay) gives them, and pruning its
report changes nothing. Only a replay `get_run` gives `replay` `null` for (one
stored before protocol `0.2.2`, or one whose stored verdicts are incomplete) reads
its report, and only it can raise a `replay_report_*` reason. With any of the five, every change but a
`new` one is `inconclusive`: without the replay's verdicts, nothing can be ruled
resolved or persisted.

**A defect in one run, a suspicion in the other.** A defect one run lacks while
that run has the same finding (method, path, invariant, status and identity)
among its [LLM suspicions](run-detail.md#llm-suspicions) is neither
`possibly_resolved` nor `new`: it is `inconclusive`, once, in `changes`, with
`before_id` and `after_id` naming the finding in each run, one of them a
suspicion, and the `grounds_changed` caveat. Its suspicion leaves
`llm_suspicion_changes` unless both runs have it. `grounds_changed` degrades no
other change.

**Per endpoint.** A run exercised an endpoint when it reached the wire for it and
did not leave it unprobed, an endpoint reached by a transition included, and so
does an endpoint with a finding that only a shrink reached, as a `stateful` shrink
can. A defect
the `after` run lacks, on an endpoint it did not exercise, is `inconclusive`, never
`possibly_resolved`. Every other `after` or `pair` reason makes any defect the
`after` run lacks `inconclusive`; `scope_differs` does not: a defect on an endpoint
the `after` run exercised is ruled as usual, and a `new` one on an endpoint the
`before` run did not exercise stays `new`. Scope is kept per method and path, not
per identity: an endpoint exercised under one identity counts as exercised for a
defect recorded under another ([ADR-195](../adr/core.md#adr-195)).

**Against a replay**, a defect meets the replay's `defect_verdicts` with its own
identity: method, path, invariant, status and, for `access_control`, the identity
that sent it. It is `persisted` when one of them is `present`, and its
`after_count` is how many of them are: the recorded defects with that identity the
replay saw present, counted the way `before_count` counts them. It is
`possibly_resolved` only when every one of them is, and `inconclusive` otherwise.
A `present` verdict is keyed on where the request was recorded, not on its
invariant: a defect never reads resolved by mistake, but it can read present
because another invariant at the same place still breaks. A defect the replay
ruled `inconclusive` for want of a witness, or for refused credentials, is
`inconclusive` here too ([Replay verdicts](#replay-verdicts)).

## Operation status { #operation-status }

How an operation ended: the reply's `status` and the `finished` event's.

| Value | Meaning |
| --- | --- |
| `completed` | The operation ran to its end. |
| `cancelled` | The client asked the operation to stop. |
| `failed` | The operation could not finish. |
| `safety_breached` | Requests reached a route the safety guard held back. |

`run_pipeline`'s own status ranks its stages: a safety breach outranks a stop
request, which outranks a failure; otherwise it is `completed`.

## Stage status { #stage-status }

How one stage of `run_pipeline` ended: the `status` of a `stage_finished` event
and of each entry in the reply's stage list.

| Value | Meaning |
| --- | --- |
| `completed` | The stage ran to its end. |
| `failed` | The stage could not finish. |
| `skipped` | The stage had nothing to do in this pipeline and did not run. |
| `stopped` | The stage stopped at the client's request. |

The execution stage reads the run's own outcome: a run that breached the safety
guard ends the stage `failed`, a cancelled one `stopped`.
