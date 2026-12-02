# Run Report

Every run saved through the [storage engine](../modules/storage/index.md) - `fuzz` or
`replay` - leaves a run report: the same document rendered three ways, so a
`report.json` pulled off disk, the panels `inspect --run <id>` prints, and the
object `--json-output` writes to stdout never disagree about what a run found.

The CLI uses the same report language for live runs and saved results. The
sections below explain the complete report model; for a quick explanation of
what appears in the terminal, see [Reading a run](#reading-a-run).

## Reading a run

`fuzz`, `replay`, `get_run` and `get_finding` use the same few words:

| Word | Means |
| --- | --- |
| **problem** | One distinct way the API misbehaved: the same rule broken at the same endpoint with the same status, already grouped. |
| **×N** | How many requests triggered it. |
| **possible problem** | Something the engine saw but could not confirm, or a run stopped before checking it. |

A run is presented in sections:

- **Problems.** Worst first, with the rule, endpoint, status and, for the three worst, evidence and an approximate `curl` reproducer.
- **Endpoints.** What happened to each endpoint the run reached, including hits and response status.
- **Artifacts.** The trace and the JSON and HTML reports left on disk.
- **Observations.** Signals such as a deadline, authentication refusals, repeated errors or an unfaithful replay.

The headline counts problems, not the findings that make them up: three
findings of the same rule at the same endpoint are `1 problem`, while
`get_run` still names the individual findings.

Three details of what the terminal shows:

- **Which findings a problem stands on.** In a `fuzz` report each problem ends with
  `findings #426, #428`, the ids `get_finding` takes. The run is read back from the store to
  know them, so they are left out if the core cannot answer.
- **Problems about the contract.** When the API and its contract disagree on something harmless,
  such as a documented response the API never sends, the report counts them in one line
  (`Not listed: 1 problem about the contract (×59)`) and `get_run` lists them. A run with only
  those lists them in full.
- **The footer.** `analysis #49 · run #50 · stateless/security` gives the analysis, the run and
  the execution mode with the strategy it used. A run starts with the same pair
  (`fuzz: starting · stateless/security`), followed by what that strategy changes when the core
  declares it.

!!! info "Strategy names"
    Reports use the strategy's own name (`security`, `conformance`, `smoke`, `exposure`,
    `default`). Older runs stored the label `hacker` for what is now `security`; the CLI shows
    the new name whenever the run carries it.

## What a run leaves

Alongside the execution trace, a saved run writes two run-level artifacts:

| Kind | Filename | Contents |
| --- | --- | --- |
| `report_json` | `report.json` | The document below, as canonical JSON. |
| `report_html` | `report.html` | A self-contained, shareable HTML page rendering the same document. |

Both live under the artifacts root, in `runs/<run_id>/<sha256>/` - see the
[artifact layout](../modules/storage/artifacts.md#layout) - indexed in the `artifacts`
table like the trace - see the [data model](../modules/storage/data-model.md) for the
`ArtifactRecord` shape.

Neither file is critical, unlike the trace: both are derivable from data
already in the database, so losing one never threatens reproducibility. A
fuzz run's report regenerates byte-for-byte from its persisted metrics,
endpoint stats and crashes; a replay's report additionally needs the
verdicts, which are not persisted, so regenerating it means running `replay`
again - cheap and deterministic, which is the point of the command.

The document carries no generation timestamp - the only temporal fact it
carries is the run's own `executed_at` - so rebuilding the same run's report
is byte-identical, and a byte-identical rebuild is recognized as the file
already on disk instead of writing a duplicate.

Being heavy and regenerable is exactly what makes the report pair the
primary target of [`prune`](cli-reference.md): a retention pass deletes old
reports first (after showing its plan and asking), while the critical trace
is only ever compressed - or deleted under the explicit `--include-traces`
consent. Deleting a run's reports removes nothing the database still holds:
its metrics, endpoint stats and crashes stay queryable through `history` and
`inspect`.

## The `report.json` schema

`ReportDocument` is a frozen, `extra="forbid"` Pydantic model: a pure function
of persisted run data, never a live object. Its `schema_version` is `1.33`.
The version changes when a reader must account for a new or changed field.

The changelog is intentionally compact: **additive** versions preserve the
existing shape, while **non-additive** versions require readers to account for
renamed, removed or reinterpreted fields. For the complete field meanings, see
the schema table below.

??? note "Schema version history"

    | Version | Compatibility | Changes |
    | --- | --- | --- |
    | `1.33` | Additive over 1.32 | Adds `resend` and `untried` on each entry of `unconfirmed_findings`, `tenant_probe_skipped` on each endpoint, the `unprobed_reason` value `required_attribute_unheld`, the `grounds.downgraded` value `attribute_not_stated`, the `producer_notes[].kind` value `union_refinement_dropped`, the `access_control` rule `required_attribute` with its `expected` keys `attributes` and `missing_attributes`, and the `sensitive_data_exposure` rules `format_password.response.<field>` and `foreign_credential`. |
    | `1.32` | Additive over 1.31 | Adds the invariant `unresponsive_endpoint`, the truncation reason `endpoint_unresponsive`, and `inconclusive_reason` on each entry of `replay.verdicts` and `replay.defect_verdicts`; the `producer_notes[].kind` values `unresolved_rule` and `contradicted_by_its_rule`, the `grounds.downgraded` value `pattern_on_transformed`, the `unjudged_because` value `no_expectation`, and the `access_control` rule `tenant_isolation`. A `role_only` finding's `expected` carries `roles`, a list, and still `role` when the policy names exactly one. |
    | `1.31` | Additive over 1.30 | Adds `run.identities`, what each valid identity's credential went through; `endpoints[].ends_session`; the truncation reason `credentials_lost`; the signal cause `identities_retired`; `coverage.endpoints_never_succeeded`; the `held_back_by` value `skipped_by_project`; and the `producer_notes[].kind` `declared_login_unseeded`. |
    | `1.30` | Additive over 1.29 | Adds the `grounds.downgraded` values `contradicted_by_seed` and `contradicted_by_bounds`, and the `producer_notes[].kind` `contradicted_by_spec`. |
    | `1.29` | Additive over 1.28 | Adds `analysis.preset`, the preset the run was one of, and `analysis.options`, the options it used. |
    | `1.28` | Additive over 1.27 | Adds `llm_suspicions`, `producer_notes`, `recurring_findings` and `run.producer`; `grounds` and the request's `origin`, `seed_case_id` and `seed_case_description` on every finding; `covered_by` on every LLM suspicion; `findings_llm_suspicions`, `findings_llm_suspicions_covered`, `stateful_chains` and `contract_items` in `metrics`; `requests_shrink`, `consumer_values`, `contract_usage`, `findings_llm_suspicions` and `requests_refused` on each endpoint; the signal cause `credentials_refused`; `extra` and `extra_run` in `budget_by_phase`; `latency_samples_ms` on a `control`; `observed_payload` and `observed_headers` on every unconfirmed finding; `details` on the envelope's `error`. `planned` is the strategy's share alone. |
    | `1.27` | Additive over 1.26 | Adds the signal cause `contracts_unproduced`. |
    | `1.26` | Additive over 1.25 | Adds `starved` to each phase of `endpoints[].budget_by_phase`, and `finding_id` to each entry of `replay.defect_verdicts`. |
    | `1.25` | **Not additive** over 1.24 | Removes `analysis.strategy_mode`; `run.truncation.endpoint_id` is `null` with reason `flaky_generation`; adds the signal causes `run_truncated` and `requests_unanswered` and the observation marker `inferred_rule_database_error`. |
    | `1.24` | Additive over 1.23 | A `control` can carry `attribution`, `peer`, `occupancy` and `known_answer`, and carries `source`. |
    | `1.23` | Additive over 1.22 | `unconfirmed_findings` can have `state: refuted`, with the refuting `control` and an explanatory `summary`. |
    | `1.22` | Additive over 1.21 | Adds canonical `analysis.strategy`, keeps the `strategy_mode` label, and adds `analysis.examples_per_endpoint`. |
    | `1.21` | Removes `defects[].stack_trace`; otherwise additive | Adds finding classification and evidence fields, severity ordering, `metrics.findings_refuted`, transition payload and response fields, `load_unjudged`, and replay verdicts. |
    | `1.20` | Additive over 1.19 | Adds endpoint phase, attack-family and budget maps; load-profile remeasurement; and the `contract_completeness` invariant. |
    | `1.19` | Additive over 1.18 | Adds `information_disclosure`, `sensitive_data_exposure`, `reflected_payload`, `mass_assignment` and `input_induced_timeout`. |
    | `1.18` | Additive over 1.17 | Adds the `input_validation` invariant and the `engine_failure` truncation reason. |
    | `1.17` | Additive over 1.16 | Adds `run.production_duration_ms`; it is `null` without a producer and for replays. |
    | `1.16` | Additive over 1.15 | Adds `endpoints[].held_back_via`, new unprobed and signal causes, and separate counting for stateful shrinking requests. |
    | `1.15` | Additive over 1.14 | Adds `run.inference_cost` with estimated and actual values. |
    | `1.14` | Additive over 1.13 | Adds `run.contract_cache` with hit and miss counts. |
    | `1.13` | **Not additive** over 1.12 | Renames `crash_count` to `findings_confirmed` and `occurrences` to `represented_findings`; adds oracle scope, endpoint truncation, transition coverage and `safety_breached`. Empty absence markers become `null`. |
    | `1.12` | Additive over 1.11 | Adds truncation details, the target-down verdict, endpoint outcome and held-back-transition maps, and `body_fingerprint` for unconfirmed findings. |
    | `1.11` | Additive over 1.10 | Adds `endpoints[].unprobed_reason`, including `declared_public` and `access_undeclared`. |
    | `1.10` | Additive over 1.9 | Adds performance `load_profile` steps with concurrency, latency distribution and degradation status. |
    | `1.9` | Additive over 1.8 | Adds `endpoints[].held_back_by`, the safety-guard reason for excluding an endpoint. |
    | `1.8` | Additive over 1.7 | Adds `endpoints[].undecided_rules` for rules the oracle could not decide. |
    | `1.7` | Same JSON shape as 1.6 | Makes `rule_id` available on every finding and `rule_description` on every defect. |
    | `1.6` | Additive over 1.5 | Replaces the bare stateful flag with the execution mode in `analysis`. |
    | `1.5` | Additive over 1.4 | Adds rule identifiers and descriptions to defects and rule identifiers to unconfirmed findings. |
    | `1.4` | Additive over 1.3 | Adds the top-level `producer_exclusions` list. |
    | `1.3` | Additive over 1.2 | Adds `endpoints[].starved_identities`. |
    | `1.2` | Additive over 1.1 | Adds the top-level `unconfirmed_findings` list. |
    | `1.1` | Additive over 1.0 | Adds `run.signal`, `run.signal_causes`, `coverage` and `endpoints[].examples_planned`. |

The table below is the top-level map of `report.json`. It is a quick index:
use it to find a field group, then follow the links and detailed sections
below for the exact meaning of nested values.

??? note "Top-level fields"

    | Field | Description |
    | --- | --- |
    | `tool` | Which tool produced the document (`name`), and the engine version that ran the analyzed API. |
    | `project` | The analyzed project's name. |
    | `analysis` | The recipe the run executed: id, label, `strategy`, execution mode (`stateless`, `stateful`, `performance`, `resilience`, `auth`), `examples_per_endpoint`, and the repo hash it was generated against; `preset`, the preset the run was one of (`null` for a custom run), and `options`, the options the analysis's original run used after the project's and the strategy's defaults, which a replay shows unchanged (see [what a run keeps](../modules/core/protocol/presets.md#run-options)). |
    | `run` | The run's own identity and outcome: id, ordinal, origin (original/replay), `executed_at`, duration, [`status`](../modules/core/protocol/vocabularies.md#run-status), [`oracle_scope`](../modules/core/protocol/vocabularies.md#oracle-scope) - which oracles judged its responses - `fidelity`, its [comparability mark](../modules/core/protocol/vocabularies.md#comparability), `signal`/`signal_causes` (see below), and - when the run was cut short - `truncation` (`reason`, `endpoint_id` - `null` only with reason `flaky_generation`, which no endpoint caused - `detail` and `target_down_verdict`), otherwise `null`. It carries `producer` (`none`, `fixture` or `inference`; `null` for a replay), and always `production_duration_ms`, `contract_cache` and `inference_cost`, which are `null` without a contract producer (see [The run's inference](#the-runs-inference)). It carries `identities`, what each valid identity's credential went through: whether it was accepted before the run, its witness, whether the run retired it and after which operation, and how many times it was logged in again (see [`run.identities`](../modules/core/protocol/vocabularies.md#run-identities) and [Identities and sessions](identities-and-sessions.md)); `[]` for a replay. |
    | `metrics` | The finding funnel and request counters, `null` when a run recorded none. `findings_flaky`, `findings_unverified` and `findings_refuted` count occurrences, not distinct defects ([what each counter counts](../modules/core/protocol/run-detail.md#metrics)); `findings_refuted` counts, apart from `findings_flaky`, the occurrences whose control request showed the same signal, so the input was not the cause. `total_requests` counts the requests the run built to explore the API; `requests_shrink` counts, apart, the requests shrinking put on the wire to reduce failures to their minimal form, in stateless and stateful runs alike, so the two never overlap. A liveness probe, the request a stateless run re-sends after a streak of server errors to check the target is still up, counts in neither. |
    | `endpoints` | One entry per endpoint touched: requests, `examples_planned`, raw findings, confirmed findings (`findings_confirmed`), its latency distribution, `starved_identities` - the labels of any declared identities a phase's budget at the endpoint could not fund, the union of the phases' `starved`, so an identity listed here may still have been sent requests in other phases; empty unless the run split budget by identity and ran short of it - and `undecided_rules` - the ids of any declared rules the oracle evaluated here and could never decide (a rule left undetermined on every response, e.g. a numeric rule on a header declared `integer`), empty unless the run's mode accounts for them (`stateless`, `performance`) and some rule stayed undecidable - and `held_back_by` - why the safety guard kept this endpoint out of the run (`external_side_effects`, `skipped_by_project` for an operation the project asked to skip, `write_operation`, `assumed_write`, or `unsafe_method_outside_run` for a follow-up outside the run; see [the hold reasons](../modules/core/protocol/vocabularies.md#hold-reason)), `null` when it was probed - and `held_back_via` - the id of the endpoint whose risk flag held this one back (its own id when its own flag did; for a follow-up held outside the run, the endpoint that declared the transition), `null` exactly when `held_back_by` is. A held endpoint's entry carries zero requests unless the run breached the guard - and `load_profile` - the per-step latency a performance run's concurrency ladder measured here (`concurrency`, the step's `latency` distribution, whether that step `degraded` - `null` when the step or its baseline was measured on no samples - and `remeasured`, the confirmation window's distribution or `null`), empty unless the run used a ladder - and `unprobed_reason` - why an `auth` or `resilience` run sent nothing there, or a `stateful` run never reached it (see [Unprobed endpoints](#unprobed-endpoints)), `null` when the endpoint was probed or held back for another reason - and `tenant_probe_skipped` - why an `auth` run crossed an endpoint that qualifies for the probe from another tenant without sending it (`no_tenant_pair` or `resource_unprovisioned`, see [the values](../modules/core/protocol/vocabularies.md#tenant-probe-skipped)), `null` when the probe was sent or does not apply. The HTML report shows this reason, or the safety guard's hold, in a **Not probed** column; a hold names the other endpoint (`via ...`) only when another endpoint's flag decided it. It also carries `truncation` - why this endpoint's own pass was cut short (`{reason, detail}`, see [the reasons](../modules/core/protocol/vocabularies.md#truncation-reason)), `null` when it ran to completion - `by_category` - the requests per outcome category - `held_back_transitions` - each follow-up endpoint the safety guard kept from being sent after this one, mapped to why - and four phase maps: `by_phase` (requests per phase), `findings_by_phase` (raw findings per phase; a load step's degradation counts under `valid`), `by_attack_family` (requests per attack family) and `budget_by_phase` (each phase's `planned` examples, the `carried_in` examples an earlier phase of the same identity left unspent, and the identities it `starved`, left with zero examples in that phase; see [Budget per phase](../modules/core/protocol/run-detail.md#budget-by-phase)), each `{}` when the run counted nothing for it; a mode that does not plan by phase leaves `budget_by_phase` `{}`. Each phase of `budget_by_phase` also says what a producer's contract added on top of the strategy's `planned` share (`extra`) and how much of it ran (`extra_run`). The entry also carries `findings_llm_suspicions`, `requests_shrink` (the requests confirming a finding sent here, apart from `requests`), `requests_refused` (its `requests` answered `401` or `403`, `null` for a run stored before it was kept; see [Requests refused their credentials](../modules/core/protocol/run-detail.md#requests-refused)), `consumer_values` (in a `stateful` run, where its consumed values came from), `ends_session` (`{disposition, source}`: whether the run took it for an operation that ends the caller's session, what it did with it and who said so, `null` when nobody did; see [`ends_session`](../modules/core/protocol/vocabularies.md#ends-session)) and `contract_usage` (every item a producer's contract gave it and what the run did with each; see [the contract's account](../modules/core/protocol/run-detail.md#contract-usage)). |
    | `coverage` | The [endpoint dispositions](../modules/core/protocol/vocabularies.md#coverage) behind the run - `declared`/`targeted`/`excluded`/`filtered`/`reached_by_transition`/`exercised` counts plus `excluded_endpoints` (method, path, reason; a withheld endpoint's reason starts `withheld:`) and `reached_by_transition_endpoints` (`method`, `path`), the endpoints the spec never declared that a stateful transition reached, never counted in `declared` - and `endpoints_never_succeeded` (`method`, `path`), the targeted endpoints that got at least ten responses and none a `2xx` or `3xx`, `[]` in an `auth` or `resilience` run; it informs and never degrades the run, and the HTML report lists them under **Endpoints that never succeeded** with what to do (see [the list](../modules/core/protocol/vocabularies.md#endpoints-never-succeeded)) - `null` for a replay, which never compiles. |
    | `producer_exclusions` | One entry (`method`, `path`, `reason`, `disposition`) per endpoint whose contract the inference producer could not deliver or the run could not use - see [`fuzz`'s contract producer](cli-reference.md). The [`disposition`](../modules/core/protocol/vocabularies.md#producer-exclusion-disposition) says what became of it: `schema_only`, fuzzed from its schema alone, or `withheld`, never fuzzed as a target because its contract declared a risk flag and could not be used. Empty when no producer ran, when the fixture producer ran (it aborts rather than drop), or when nothing was dropped. |
    | `llm_suspicions` | One entry per finding that reproduced against a rule only the model assumed, shaped like `defects` plus `covered_by`, the confirmed defect that already covers it (`null` when none does); never counted as a defect, never in the signal. See [Defects and LLM suspicions](findings-and-suspicions.md) and [a suspicion a defect already covers](../modules/core/protocol/run-detail.md#covered-suspicions). |
    | `producer_notes` | What the run's producer lost or retried on each endpoint (`method`, `path`, `kind`, `subject`, `detail`, `from_cache`); `[]` when it lost nothing or there was no producer ([kinds](../modules/core/protocol/vocabularies.md#producer-note-kind)). |
    | `recurring_findings` | `undeclared_response_field` findings that show the same symptom on two endpoints or more, grouped; derived, no count changes ([recurring findings](../modules/core/protocol/run-detail.md#recurring-findings)). |
    | `defects` | One entry per crash, ordered by [`severity`](../modules/core/protocol/vocabularies.md#severity), then by the invariant's place in the engine's registry (the same order the live crash tables render): identity, reproducer, its classification, summary and evidence (see [What a finding says](#what-a-finding-says)), and what the run observed - the same shape `inspect --crash <id>` and `compare` project a crash through. Every crash carries `rule_id` and `rule_description`: the business rule the contract declared for a business-rule or access-control finding, the accepted field (`<zone>.<field>`) for an input-validation finding, the rejected field the response names (`<zone>.<field>`, or `request`) for a contract-completeness finding, or the rule the invariant enforces on its own for every other one. The HTML report labels a declared rule by its kind: **Business rule**, **Declared schema** for an input-validation finding, or **Incomplete contract** for a contract-completeness one. |
    | `unconfirmed_findings` | One entry per finding the run saw but never confirmed as a crash - see below. Empty for a replay. |
    | `replay` | What only a replay knows - `fidelity`, `divergences`, `verdicts` (one per recorded request that violated an invariant), `defect_verdicts` (one per defect the recorded run confirmed: `finding_id`, the confirmed finding it rules on, `method`, `path`, `status_code`, `invariant_violated`, `rule_id`, `identity_label`, `verdict`, and `inconclusive_reason` when the verdict is `inconclusive`, which the HTML report shows in a **Why inconclusive** column) and `judged` (`oracle_scope`, `recorded_defects` and how many are `present`, `possibly_resolved` or `inconclusive`) - `null` for an original run. See [replay verdicts](../modules/core/protocol/vocabularies.md#replay-verdicts). |

### What a finding says

Every entry of `defects`, `llm_suspicions` and `unconfirmed_findings` carries the same eight fields,
those of the first finding of its group for an unconfirmed one. How each is
filled per invariant is in [Findings: taxonomy and
evidence](../modules/specforge-engine/findings.md).

| Field | Shape |
| --- | --- |
| `category` | The kind of defect ([values](../modules/core/protocol/vocabularies.md#category)), fixed per invariant; `null` without the engine. |
| `severity` | How serious it is ([values](../modules/core/protocol/vocabularies.md#severity)); `null` without the engine. |
| `summary` | What happened, in one sentence, built from the observation when the report is built. Plain text that may hold code spans between backticks for a value, a field, a header or a schema keyword it names, and no other markdown ([what a finding carries](../modules/core/protocol/run-detail.md#finding-text)). |
| `observation` | `expected`, `observed`, `location` (`{scope, path}`, see [scopes](../modules/core/protocol/vocabularies.md#location-scope)) and `marker`. |
| `request` | `url` (no userinfo, query or fragment), `poisoned_zone`, `poisoned_field`, `attack_family`, `trigger_fields`, and where the payload came from: `origin` (`drawn`, `witness` or `seeded`), `seed_case_id` and `seed_case_description`. |
| `grounds` | What the rule the finding cites rests on: `basis` (`stated` or `assumed`), `quote`, `downgraded` and `origin` (the file and lines, or the place in the specification); `null` for a rule no producer grounded. See [where a finding comes from](findings-and-suspicions.md#where-a-finding-comes-from). |
| `response` | `content_type`, `headers` (redacted) and `latency_ms`. |
| `control` | `status_code`, `latency_ms` and `error` of the control request the finding was judged against; on an unconfirmed finding, the control that got no answer; `null` when none was sent. `source` says where the answer comes from (`sent`, `reproduction`, `earlier`, `not_tried`); `attribution`, `peer`, `occupancy` and `known_answer` hold the further requests sent, and are absent or `null` when not sent; `latency_samples_ms` holds each latency of a `latency_sla` finding's request sent alone after the load (see [Control requests](../modules/specforge-engine/control-requests.md#evidence)). |

A finding stored before 1.21 reads back `observation`, `request`, `response` and
`control` as `null`; its `category`, `severity` and `summary` are derived when it
is read, so they are always present. Each step of a stateful defect's
`transition_sequence` carries its `payload` by zone and its `response_body`, both
redacted; a body over 4096 characters is cut to its first 4096 as text, and
`response_body_truncated` says whether it was.

### The run's inference

Three `run` fields describe how the run's contracts were produced. Each is `null`
when it does not apply, never `0`: a `0` is a real measurement.

| Field | Shape | `null` when |
| --- | --- | --- |
| `production_duration_ms` | How long producing the contracts took, tracing and pricing included. | the run had no producer, and always for a replay |
| `contract_cache` | `{hits, misses}`: how many contracts the contract cache reused and how many were inferred. | the run had no cache, and always for a replay |
| `inference_cost` | `{estimated, actual}`, each `{input_tokens, output_tokens, cost_usd}`: what the inferences were estimated to cost before the run, and what they cost, failed inferences included. | the run had no inference producer, and always for a replay |

Inside `inference_cost`, `cost_usd` is `null` when the model has no known price,
or when a failed inference's cost is unknown; it is never reported as `0` for
either. A run the cache answered whole carries real zeros.

### Unprobed endpoints

`endpoints[].unprobed_reason` says why an `auth` run crossed nothing, a
`resilience` run sent nothing, or a `stateful` run that was not cut short never
sent a targeted endpoint:

| Value | Meaning |
| --- | --- |
| `declared_public` | The access policy is public: there is nothing to cross. |
| `access_undeclared` | The contract declares no access policy. |
| `owner_producer_missing` | Nothing in the run produces the owner's resource or one it depends on; a producer the safety guard held back counts as missing. |
| `owner_chain_cyclic` | The owner's resource depends on itself through its producers. |
| `owner_resource_unprovisioned` | Every attempt to create the owner's resource failed, or its producer has no payload; the attempts are in the trace. |
| `required_role_unheld` | No declared identity holds any of the required roles. |
| `required_attribute_unheld` | An identity holds one of the required roles, but none holding one declares every attribute the contract states the policy also requires; declare them under `attributes` in the identities file. |
| `owner_identity_missing` | `resilience` only: no valid identity is declared to own the resource, so the owner-only endpoint was not attacked. |
| `link_target_reserved` | A state link of the endpoint, or of every producer of the owner's resource, writes a bound value into a credential or `Content-Type` header, so nothing was sent. |
| `link_value_never_produced` | `stateful` only: the exploration drew the endpoint and sent its producers before it, but they never returned a value it could use. The producers' requests are in the trace. |
| `rule_never_drawn` | `stateful` only: the exploration never drew the endpoint, or could never draw arguments for it. |
| `link_producer_missing` | `stateful` only: nothing in the run produces a value the endpoint consumes, or one its producers depend on; a producer held back by the safety guard counts as missing. |
| `link_chain_cyclic` | `stateful` only: the producers of a value the endpoint consumes depend on it themselves. |
| `link_producer_cut_off` | `stateful` only: the endpoint's producer was cut off, by its breaker or the run stopping, before it returned a value. |
| `link_value_other_identity` | `stateful` only: the endpoint is a read whose producers returned nothing it could use, and only sequences of another identity had produced such a value; a sequence never takes another identity's values. |

The `stateful` reasons leave the run's signal `degraded` with the cause
`stateful_endpoints_unsent`.

### Endpoints that degrade under load

When a performance run used a concurrency ladder and some step degraded, the live
`fuzz` summary and `inspect --run <id>` detail print an extra table, **Endpoints
that degrade under load**, with one row per measured step of every endpoint that
degraded, baseline included:

| Column | Shows |
| --- | --- |
| Endpoint | The method and path whose latency grew under load. |
| Concurrency | The step: how many requests were in flight while it was measured. |
| p95 (ms) | That step's nearest-rank p95 latency. |
| Degraded | Whether the step's p95 exceeded what its concurrency predicts from the baseline, beyond the run's tolerance, in both the first measurement and the confirmation. |

The table only appears when at least one step degraded, and carries a hint naming
the tolerance the run judged against. Endpoints whose ladder stayed within the
tolerance are left out of the table; their full per-step profile, like everyone
else's, stays in `load_profile` in `report.json`. A stored profile that does not
decode into ladder steps is listed as is under **Endpoints with a malformed load
profile**. The HTML report does not carry this table.

When requests reached a route the safety guard held back, the HTML report opens
with a notice listing each such route with its method, path, hold and request
count; when the guard held back follow-up
transitions, a **Transitions held back by the safety guard** section lists them
with why.

### Unconfirmed findings

A **crash** (an entry in `defects`) is a finding the run reproduced against a rule
the specification declares, your code states, or the invariant itself enforces. A
finding reproduced just as well against a rule only the model assumed is an **LLM
suspicion**, listed in `llm_suspicions` and in the HTML report's **LLM
suspicions** section, never among the defects; see
[Defects and LLM suspicions](findings-and-suspicions.md). The suspicions a
confirmed defect already covers come last there, folded, each naming that defect.
Not every
finding gets that far: some are seen but never reproduce, some are collected
right before the run is cut short and never checked, and some reproduce but a
control request shows they are not defects. `unconfirmed_findings`
carries those, so the document reports what a run saw as well as what it proved.
Each entry has no reproducer - nothing shrank it, so there is no minimal payload
and no response body to show - only the finding's signature, how often it was
seen, and what its first occurrence sent and observed:

| Field | Description |
| --- | --- |
| `method` / `path` / `phase` | Where the finding was seen and in which phase. |
| `invariant_violated` | Which invariant the finding broke. |
| `rule_id` | The rule the finding broke: the business rule the contract declared, the accepted field for an input-validation finding, or the rule intrinsic to the invariant. There is no `rule_description` here - an unconfirmed finding has no reproducer to carry it. |
| `status_code` | The failing response's status, or `null` when none was recorded. `0` means the request got no response at all (a transport failure). |
| `identity_label` | The identity the finding was observed under, or `null` when the run declared none. |
| `state` | `"flaky"`, `"unverified"` or `"refuted"` (see below). |
| `represented_findings` | How many raw findings this entry stands for, at least `1`: itself, the unshrunk occurrences of its group, and the duplicates folded into it. It weighs the finding; no defect count adds it up. |
| `body_fingerprint` | The shape of the response body that grouped the finding; `""` when the response had no body. |
| `observed_payload` / `observed_headers` | The payload, by zone, and the headers the first request of the finding's group sent, redacted as a defect's reproducer is and never cut for size; `null` for a finding stored before 1.28 (see [the observed request](../modules/core/protocol/run-detail.md#observed-request)). |
| `resend` | What re-sending the finding's own request got back when it did not reproduce (`status_code`, `latency_ms`, `error`): on a `flaky` finding, and on an `unverified` one whose re-send was refused a permission; `null` otherwise (see [What a re-send got](../modules/core/protocol/run-detail.md#resend)). |
| `untried` | Why an `unverified` finding with neither `control` nor `resend` was not retried (see [the reasons](../modules/core/protocol/vocabularies.md#untried-reason)); `null` otherwise. |
| `category`, `severity`, `summary`, `observation`, `request`, `response`, `control` | As on a defect (see [What a finding says](#what-a-finding-says)). |

The list is ordered by severity first, then by the invariant's place in the
engine's registry (the same order as `defects`), then by `represented_findings`,
most first. The three **states** answer *why* a finding never became a crash:

| State | Meaning |
| --- | --- |
| `flaky` | Seen, but it did not reproduce when the engine tried to confirm it. Stateless, stateful, performance (for a finding judged against the contract) and resilience runs report these (a resilience server error is flaky when its attack, resent twice, does not get it back every time), and `metrics.findings_flaky` counts every such event. |
| `unverified` | Collected but never checked: the run stopped before it could be confirmed, or its control request got no answer, or an answer that cannot judge it (a rejection, a success with nothing to echo in), so there was nothing to judge it against. Such an entry carries that control in `control`; one with no control says why in `untried`. A finding whose re-send was answered `403` where its own request was not refused is unverified too, not flaky: the run lost a permission and could not check it again, and `resend` shows that answer. In an `auth` run, every finding judged against the contract is unverified: the crossing controls access, not the contract its answer may break. An access breach and a crash are confirmed. |
| `refuted` | It reproduced, but its control request showed it is not a defect: the same request without the suspicious input showed the same signal, or, for a rejection that names no field, the same request with fresh values was accepted once and rejected the same way when sent again, a conflict with stored state such as a unique field; or another identity got the same rejection for a value the first caller had accepted; or the same request from the same caller was accepted earlier in the run (`control.source` `earlier`). Stateless, stateful and performance runs report these. A refuted finding has no request to replay alone: `replay_finding` fails with `REPLAY_NOT_REPRODUCIBLE`. Its `control` is the request that refuted it (the accepted one, for a state conflict), and `metrics.findings_refuted` counts it. A refutation can be wrong: check the control. |

A confirmed resilience defect also carries a `control`: the clean base request
sent after its attack was confirmed, and its `summary` says whether the attack
left the endpoint broken or the endpoint recovered.

A flaky finding whose signature matches a confirmed crash is folded into that
crash and shown once, as a defect - never twice. `compare` stays
confirmed-only: it diffs the `defects` of two runs and never reads
`unconfirmed_findings`, so an unconfirmed finding never shows up as a
regression or a fix.

The HTML report gains a matching **Unconfirmed findings** section, listing the
same entries with a one-line explanation of each state: a flaky finding reads
*"seen N time(s) but could not be reproduced"*, an unverified one *"never
checked because the run stopped"*, a refuted one that a control request showed it
is not a defect and that the control is worth checking. Its **Request sent**
column folds the observed payload and headers. That table carries a **Rule** column, showing
the rule id only for a finding whose rule the contract declared (a business-rule
or access-control finding) and a placeholder for every intrinsic invariant, whose
rule id merely repeats the invariant.

Each confirmed defect names its rule too, but the row it shows depends on where
the rule came from. A defect whose rule the contract declared gains a **Business
rule** row reading `<id> — <description>`. A defect on an intrinsic invariant
gains a plain **Rule** row showing that invariant's requirement in one sentence —
the id there is dropped, since it would only repeat the invariant name.

`run.signal` is `"clean"` or `"degraded"`, `null` for a replay (coverage is a
compilation-time fact a replay never produces, so trustworthiness there is
read from `fidelity` instead); `run.signal_causes` lists why when degraded, in
render order - `no_responses`, `requests_unanswered` (an endpoint left at least
three of its requests, and at least 5 % of them, with a timeout or an availability
failure), `credentials_refused` (a targeted endpoint got responses and every one was a `401` or `403`; never in an `auth` run), `identities_retired` (an identity lost its credential mid-run and the run sent nothing more under it), `endpoints_excluded`, `contracts_unproduced` (the producer left one or
more endpoints without a contract), `withheld_by_safety_guard`,
`access_policy_undeclared`, `access_preconditions_unmet` (an `auth` or
`resilience` run left a targeted endpoint with an access policy unprobed for one
of the `owner_*`, `owner_identity_missing`, `required_role_unheld` or `link_target_reserved` reasons above), `stateful_endpoints_unsent` (a `stateful` run never sent a targeted endpoint, for `rule_never_drawn` or one of the `link_*` reasons), `run_cancelled`,
`run_truncated` (the run's `status` is `truncated`, even when every targeted
endpoint received requests), `endpoints_unreached` and/or `load_unjudged` (a load profile judged no step). See
[Coverage and the run's signal](cli-reference.md#coverage-and-the-runs-signal) for
what each cause means and how it is derived.

`run.truncation` and `run.status`/`run.fidelity` read from the same columns
`history` and `inspect --run <id>` already show; see the
[result vocabularies](../modules/core/protocol/vocabularies.md#run-status) for the values
`run.status` takes, and the [data model](../modules/storage/data-model.md#runs) for
`RunRecord`'s full field list.

## Machine output: `--json-output`

`fuzz`, `replay`, `inspect`, `history`, `compare` and `prune` all accept
`--json-output` (see [Core REPL Reference](cli-reference.md)). It wraps the same building
blocks - the run report document, a single defect or unconfirmed finding, a
listing, a comparison - in one envelope. `inspect --crash <id>` projects the
finding through its own shape: a confirmed id yields the defect above, a flaky,
unverified or refuted id yields the `unconfirmed_findings` entry shape instead:

| Field | Description |
| --- | --- |
| `schema_version` | Same vocabulary as the report document's. |
| `command` | The command name that produced the envelope. |
| `status` | `"ok"` or `"error"`, never both. |
| `data` | The command's payload on success, `null` on error. |
| `error` | A stable `code` plus a human-readable `message`, `null` on success. |
| `warnings` | Non-fatal issues that rode along an otherwise-successful run - empty most of the time. |

Every key is present regardless of outcome - absent data is `null` or an
empty list, never a missing key - so a consumer can always index into a known
shape. A run whose fuzzing or replay succeeded but whose save to storage
failed still emits an `ok` envelope carrying the full document (`run.id` left
`null`), with the failure riding along as a `warnings` entry: a save failure
never discards the findings a run actually produced. A degraded `fuzz` run's
`ok` envelope carries that signal the same way, as a `warnings` entry coded
`degraded_signal` naming the cause - alongside a save failure's, if there is
one.

## Error codes

Every error response uses the same envelope. Its `error.code` is drawn from a
fixed, versioned registry: one entry for each domain exception, plus fallback
codes for unexpected errors, malformed arguments and unavailable dependencies.

!!! tip "How to handle an error"
    Branch on the stable code, not on the human-readable message. Messages are
    for display and may change between releases; codes are the compatibility
    contract. A refusal detected before an exception is raised, such as a bad
    flag or missing library, uses the same envelope rather than a separate
    panel or silent exit.

The complete registry, including the protocol-level integer codes, domain
groups and typed error data, lives in
[Protocol errors](../modules/core/protocol/errors.md).

??? note "Recently added codes"

    The current registry includes these newer CLI-facing cases:

    - **`no_matching_endpoints`** — the `--endpoint` or `--method` filters
      selected no endpoint.
    - **`coverage_accounting_failed`** — the declared-endpoint partition does
      not add up.
    - **`fuzz_no_compilable_endpoints`** — every selected endpoint was
      excluded, so `fuzz` refuses before sending requests.
    - **`fuzz_contract_producer`** — a `--contracts` fixture could not be
      loaded, declares another endpoint or was rejected during fusion.
    - **`replay_url_credentials_missing`** — `replay --base-url` is missing
      credentials required by the recorded trace.
    - **`replay_target_mismatch`** — `replay --base-url` points to a different
      host than the one recorded in the trace.
    - **`fuzz_nothing_verified`** — the run would verify no endpoint: an `auth`
      run that can cross nothing, or every endpoint held back by the safety
      guard ([`NOTHING_VERIFIED`](../modules/core/protocol/errors.md#nothing-verified)).
    - **`replay_invalid_base_url`** — `replay --base-url` is not an `http` or
      `https` URL with a host and valid port.

Codes remain stable across releases. A breaking change to the registry bumps
`schema_version`.
