# Data model

Storage keeps its data in twenty SQLite tables, built by its [migrations](migrations.md). This
page covers the fifteen of the run hierarchy, the contract cache and the saved presets; the five a finding gathers
after its run are on [Finding follow-up records](finding-records.md). Storage exposes each one
as a frozen pydantic record. A record's fields are exactly its table's columns, in order: the
repository derives its column list from the record, and a test compares that list with the
columns SQLite reports. So each table below documents the schema and the record at once.

Thirteen tables form the project → analysis → run hierarchy drawn below. Two stand outside
it: [`inferred_contracts`](#inferred_contracts), the cache of the contracts the inference
producer already paid for, keyed by what determines the prompt, and
[`user_presets`](#user_presets), the presets a user saved.

```mermaid
erDiagram
    projects ||--o{ analyses : "groups"
    analyses ||--o{ analysis_endpoints : "declares"
    analysis_endpoints ||--o| analysis_endpoint_contracts : "enriched by"
    analyses ||--o{ runs : "executed by"
    runs ||--o| run_metrics : "totals"
    runs ||--o{ run_endpoint_stats : "measures"
    analysis_endpoints ||--o{ run_endpoint_stats : "measured in"
    runs ||--o{ findings : "records"
    analysis_endpoints |o--o{ findings : "located at"
    runs ||--o{ run_producer_exclusions : "drops"
    runs ||--o{ run_producer_notes : "notes"
    runs ||--o{ run_identity_sessions : "watches"
    runs ||--o{ replay_defect_verdicts : "rules on"
    findings ||--o{ replay_defect_verdicts : "ruled by"
    analyses |o--o{ artifacts : "recipe files"
    runs |o--o{ artifacts : "run files"
```

Deleting a parent row deletes its children (`ON DELETE CASCADE`), with one exception: deleting
an analysis endpoint keeps its findings and sets their `analysis_endpoint_id` to NULL
(`ON DELETE SET NULL`). The schema and every connection turn on `PRAGMA foreign_keys`. No
foreign key reaches `inferred_contracts` or `user_presets`, so no delete in the hierarchy
touches them.

## Conventions

- **One record per table.** Frozen, rejects unknown fields, built from a row. The database assigns
  `id`, `analyses.created_at`, `runs.executed_at`, `inferred_contracts.created_at`, and
  `user_presets.created_at` and `updated_at`: a record passed to `create()` or `put()` leaves
  them `None`.
- **Structured data is JSON text.** A column holding a list or a map is `TEXT` with
  serialized JSON, and its record field says so. Storage never parses it.
- **A missing fact is NULL.** `run_endpoint_stats` never stores an empty JSON list or object.
- **No secondary indexes.** Only those SQLite creates for primary keys and UNIQUE constraints.
- **Booleans are integers.** `is_original`, `critical`, `compressed`, `replay_request_recorded`, `from_cache`, `retired`, `suspect_marked`: `0`/`1`, a `bool` in the record.

## Tables

### `projects` — `ProjectRecord` { #projects }

The root of the hierarchy: the repository a set of analyses belongs to.

| Column | Type | Null | Default | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | no | — | Primary key, assigned by the database. |
| `name` | TEXT | no | — | Human-readable project name. |
| `repo_path` | TEXT | no | — | Filesystem path to the project's repository. |

Constraints: `UNIQUE (name, repo_path)`.

### `analyses` — `AnalysisRecord` { #analyses }

The replicable recipe a run executes: resolved contracts, strategy and execution configuration.

| Column | Type | Null | Default | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | no | — | Primary key, assigned by the database. |
| `project_id` | INTEGER | no | — | The project (`projects.id`). |
| `created_at` | DATETIME | yes | `CURRENT_TIMESTAMP` | When the analysis was created; set by the database. |
| `label` | TEXT | yes | — | An optional human-readable label. |
| `generated_against_repo_hash` | TEXT | no | — | Repository hash the analysis, and its recorded trace, was generated against. |
| `strategy` | TEXT | no | — | The strategy the trace was generated with, by its canonical name (`default`, `security`, `conformance`, `smoke`, `exposure`). The core refuses to read any other value. |
| `execution_mode` | TEXT | no | — | How the trace was generated: `stateless`, `stateful`, `performance`, `resilience` or `auth`. Replay is never an analysis's mode: a replay re-sends an existing analysis's trace. |
| `execution_options` | TEXT | yes | — | The execution mode's effective options as JSON; NULL for a mode without options. |
| `execution_config` | TEXT | no | — | The execution configuration as JSON, headers already sanitized. |
| `engine_version` | TEXT | yes | — | Engine version that produced the analysis; provenance only. |
| `contracts_hash` | TEXT | yes | — | Hash of the produced contracts, ordered by (method, path); NULL when the analysis is schema-only. |
| `producer` | TEXT | yes | — | JSON provenance of the contract producer; NULL when the analysis is schema-only. |
| `repo_root` | TEXT | yes | — | The tree the analysis's run traced, relative to the project root (POSIX separators; absolute only on another drive); NULL when the run traced no code, and in a row written before schema version 2. |
| `examples_per_endpoint` | INTEGER | yes | — | The examples the run asked of each endpoint; NULL when its runner honors no count, and in a row written before schema version 6. |
| `preset_json` | TEXT | yes | — | JSON object of the preset the run was one of, as the client named it, validated by the core; NULL for a run of no preset, and in a row written before schema version 22. |
| `deadline_ms` | INTEGER | yes | — | The time budget asked per endpoint, in milliseconds; NULL when none was asked, and in a row written before schema version 22. |
| `max_cost_usd` | REAL | yes | — | The spend cap asked of the producer, in US dollars; NULL when none was asked, and in a row written before schema version 22. |
| `base_url_override` | TEXT | yes | — | The target asked for this run alone, without its credentials; NULL when the run used the project's, and in a row written before schema version 22. |

Constraints: `preset_json` is a JSON object, and `deadline_ms` and `max_cost_usd` are above
`0`, when set (CHECK); `execution_mode` is not CHECKed.

### `analysis_endpoints` — `AnalysisEndpointRecord` { #analysis_endpoints }

Every endpoint the analysis declared, plus every undeclared one a run reached: a filterable
summary, since the concrete values probed live in the recorded trace.

| Column | Type | Null | Default | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | no | — | Primary key, assigned by the database. |
| `analysis_id` | INTEGER | no | — | The analysis (`analyses.id`). |
| `method` | TEXT | no | — | HTTP method, e.g. `GET`. |
| `path` | TEXT | no | — | URL path, e.g. `/api/v1/users`. |
| `disposition` | TEXT | no | — | The partition the endpoint fell in: one of the [coverage dispositions](../core/protocol/vocabularies.md#coverage). |
| `exclusion_reason` | TEXT | yes | — | Why the compiler rejected the endpoint; set exactly when `disposition` is `excluded`. |

Constraints: `UNIQUE (analysis_id, method, path)`; `disposition` CHECK in the four
dispositions; `exclusion_reason` [paired](#paired-columns) with `excluded`.

### `analysis_endpoint_contracts` — `AnalysisEndpointContractRecord` { #analysis_endpoint_contracts }

One row per endpoint enriched with a produced contract; a schema-only endpoint has none. It
hangs off the endpoint, not the run, because the enriched contract is part of the recipe.

| Column | Type | Null | Default | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | no | — | Primary key, assigned by the database. |
| `analysis_endpoint_id` | INTEGER | no | — | The endpoint (`analysis_endpoints.id`). |
| `contract_json` | TEXT | no | — | Canonical JSON of the fused `EndpointContract`. |
| `contract_sha256` | TEXT | no | — | SHA-256 of `contract_json`. |
| `kernel_version` | TEXT | yes | — | Version of the contracts kernel (`specforge-contracts`) that shaped the contract. |

Constraints: `UNIQUE (analysis_endpoint_id)`.

### `runs` — `RunRecord` { #runs }

One execution of an analysis. The original run generates and records the trace, with
shrinking; a replay re-executes that trace without generating anything new.

| Column | Type | Null | Default | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | no | — | Primary key, assigned by the database. |
| `analysis_id` | INTEGER | no | — | The analysis this run executes (`analyses.id`). |
| `executed_at` | DATETIME | yes | `CURRENT_TIMESTAMP` | When the run started executing; set by the database. |
| `duration_ms` | INTEGER | yes | — | How long the engine ran, in milliseconds; producing the contracts is not included. |
| `production_duration_ms` | INTEGER | yes | — | How long producing the run's contracts took before the engine ran, tracing and pricing included, in milliseconds; NULL when the run had no producer, and always for a replay. |
| `executed_against_repo_hash` | TEXT | no | — | Repository hash the run was actually executed against. |
| `status` | TEXT | no | — | The materialized [run outcome](../core/protocol/vocabularies.md#run-status). `safety_breached` is not a cut: it records no truncation of its own. |
| `oracle_scope` | TEXT | no | — | [Which oracles](../core/protocol/vocabularies.md#oracle-scope) judged the responses: the contract's, or only those that need none. |
| `ordinal` | INTEGER | no | — | Position of the run within its analysis; `1` is the original. |
| `is_original` | INTEGER | no | `0` | `1` for the run that generated and recorded the trace. |
| `fidelity` | TEXT | yes | — | Replay fidelity, `exact` or `reduced`; NULL for an original run. |
| `truncation_reason` | TEXT | yes | — | Why the run was cut short (an engine reason token); NULL when it was not. |
| `truncation_endpoint_id` | TEXT | yes | — | The endpoint being explored when the run was cut short; NULL when it was not, or when the reason is `flaky_generation`, which no endpoint caused. |
| `truncation_detail` | TEXT | yes | — | What happened when the run was cut short. |
| `target_down_verdict` | TEXT | yes | — | How the target was ruled down (an engine verdict token). |
| `contract_cache_hits` | INTEGER | yes | — | Endpoints whose contract the [inferred-contract cache](#inferred_contracts) reused; NULL when the run used no cache. |
| `contract_cache_misses` | INTEGER | yes | — | Endpoints whose contract the run inferred anew; NULL when the run used no cache. |
| `inference_estimated_input_tokens` | INTEGER | yes | — | Input tokens the estimate expected for the inferences the run had to pay for; NULL when the run had no inference producer. |
| `inference_estimated_output_tokens` | INTEGER | yes | — | Output tokens the estimate expected; NULL when the run had no inference producer. |
| `inference_estimated_cost_usd` | REAL | yes | — | The estimate's cost, in US dollars; NULL when the run had no inference producer or the model is unpriced. |
| `inference_input_tokens` | INTEGER | yes | — | Input tokens the run's inferences really consumed; NULL when the run had no inference producer. |
| `inference_output_tokens` | INTEGER | yes | — | Output tokens the run's inferences really produced; NULL when the run had no inference producer. |
| `inference_cost_usd` | REAL | yes | — | What the run's inferences really cost, in US dollars; NULL when the run had no inference producer or the model is unpriced. |
| `replay_recorded_defects` | INTEGER | yes | — | How many [defect verdicts](#replay_defect_verdicts) a replay stored with its run, `0` for a replay of a run that confirmed nothing; NULL for a run that is no replay, and for a replay stored before its verdicts were kept, so an empty verdict table never reads as a replay that ruled on nothing. Not negative. |

Constraints: `UNIQUE (analysis_id, ordinal)`; `status` and `oracle_scope` CHECK in their
[closed vocabularies](#closed-vocabularies); the truncation columns are [paired](#paired-columns).

The cache and inference columns follow one null policy: NULL means the run had no producer to
report, or no price, never a zero. A run with no inference producer (a fixture producer, no
producer, and always a replay) leaves all six `inference_*` columns NULL. A run whose contracts
all came from the cache stores zeros: a real spend of nothing. An unpriced model leaves its
cost NULL while its token counts stay set. The schema alone enforces these columns, with no
check in `create()`; a write that breaks one fails as `ConstraintViolationError`:

- `contract_cache_hits` and `contract_cache_misses` are both set or both NULL, and not negative.
- The four `inference_*` token counts are all set or all NULL, and not negative.
- A cost is set only next to the token counts, and is not negative.

### `run_metrics` — `RunMetricsRecord` { #run_metrics }

The aggregate counts of one run. Coverage is not stored here: a denominator is a `GROUP BY`
over `analysis_endpoints` and `run_endpoint_stats`.

| Column | Type | Null | Default | Meaning |
| --- | --- | --- | --- | --- |
| `run_id` | INTEGER | no | — | The run (`runs.id`), and the primary key: at most one row per run. |
| `total_requests` | INTEGER | no | — | Requests the run attempted, including any that never left the client. |
| `findings_raw` | INTEGER | no | — | Violations found during exploration, before shrinking. |
| `findings_confirmed` | INTEGER | no | — | Findings reproduced after shrinking, or observed once in a mode that never shrinks. |
| `findings_unique` | INTEGER | no | — | Distinct defects found; equal to the run's confirmed rows in `findings`. |
| `findings_flaky` | INTEGER | no | — | Findings that did not reproduce after shrinking. |
| `findings_refuted` | INTEGER | no | `0` | Findings whose minimal payload reproduced but whose control request showed the same signal. |
| `findings_collapsed` | INTEGER | no | `0` | Findings never shrunk because another with their signature was. |
| `findings_unverified` | INTEGER | no | `0` | Findings left unjudged: the run was cut before shrinking, the strategy could not produce a candidate, the control could not judge them, or an `auth` crossing provoked a finding judged against the contract. |
| `requests_shrink` | INTEGER | no | `0` | Requests sent while shrinking (in a stateful run, also while minimizing the sequence); not part of `total_requests`. |
| `by_phase` | TEXT | yes | — | JSON breakdown of requests per phase. |
| `by_category` | TEXT | yes | — | JSON breakdown of requests per error category. |
| `findings_llm_suspicions` | INTEGER | no | `0` | Findings reproduced against a rule only the model assumed; not defects, so never in `findings_confirmed` nor `findings_unique`. |
| `stateful_chains` | INTEGER | yes | — | Producer chains that put at least one request on the wire; NULL outside a stateful run. |

Constraints: `findings_llm_suspicions` and `stateful_chains` not negative (CHECK); nothing else beyond the foreign key.
A row written before a column existed reads `findings_llm_suspicions` `0` and `stateful_chains` NULL. A count the run's mode does not produce stays at
its default: `findings_collapsed` is counted by the shrink phase of stateless and `performance` runs, and a mode that
never shrinks records `requests_shrink` only for what it re-sends to confirm a finding.

### `run_endpoint_stats` — `RunEndpointStatsRecord` { #run_endpoint_stats }

The per-endpoint detail of a run. The seven `latency_*` columns are the record's `latency`
field, a [`LatencyRecord`](#value-objects), sampling only requests that reached the wire.

| Column | Type | Null | Default | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | no | — | Primary key, assigned by the database. |
| `run_id` | INTEGER | no | — | The run (`runs.id`). |
| `analysis_endpoint_id` | INTEGER | no | — | The endpoint (`analysis_endpoints.id`). |
| `requests` | INTEGER | no | — | Requests attempted against the endpoint, counted like `total_requests`. |
| `examples_planned` | INTEGER | no | `0` | Examples the fuzzer planned for the endpoint, drawn or not; `requests` may exceed it. |
| `findings_raw` | INTEGER | no | — | Violations found at the endpoint, before shrinking. |
| `findings_confirmed` | INTEGER | no | `0` | This endpoint's share of the run's `findings_confirmed`; the rows sum to it. |
| `latency_count` | INTEGER | no | `0` | `latency.count`: latency samples timed, so it can be lower than `requests`; `0` tells "nothing timed" apart from zero latencies. |
| `latency_min_ms` | REAL | no | `0` | `latency.min_ms`: minimum latency, in milliseconds. |
| `latency_max_ms` | REAL | no | `0` | `latency.max_ms`: maximum latency, in milliseconds. |
| `latency_mean_ms` | REAL | no | `0` | `latency.mean_ms`: mean latency, in milliseconds. |
| `latency_p50_ms` | REAL | no | `0` | `latency.p50_ms`: 50th percentile (nearest-rank). |
| `latency_p95_ms` | REAL | no | `0` | `latency.p95_ms`: 95th percentile (nearest-rank). |
| `latency_p99_ms` | REAL | no | `0` | `latency.p99_ms`: 99th percentile (nearest-rank). |
| `starved_identities` | TEXT | yes | — | JSON list of the identity labels a phase's budget could not fund here: the union of `budget_by_phase`'s `starved`. |
| `undecided_rules` | TEXT | yes | — | JSON list of the ids of declared rules evaluated here that the run could never decide. |
| `held_back_by` | TEXT | yes | — | The risk flag that kept the safety guard from probing the endpoint; NULL when it was probed. |
| `held_back_via` | TEXT | yes | — | The id of the endpoint whose risk flag held this one back, its own id when its own flag did; NULL exactly when `held_back_by` is. |
| `unprobed_reason` | TEXT | yes | — | Why the run sent nothing here: by the mode's design, or because an access precondition could not be met (one of the [`unprobed_reason` values](../core/protocol/vocabularies.md#unprobed-reason)). |
| `tenant_probe_skipped` | TEXT | yes | — | Why `auth` crossed this endpoint without probing it from another tenant, `no_tenant_pair` or `resource_unprovisioned` ([values](../core/protocol/vocabularies.md#tenant-probe-skipped)); NULL when it probed it, when the endpoint does not qualify, in a run declaring no tenant, and on a row stored before version 33. |
| `load_profile` | TEXT | yes | — | JSON list of the concurrency-ladder steps a performance run measured here. |
| `by_category` | TEXT | yes | — | JSON object: error category → requests at this endpoint that ended in it. |
| `held_back_transitions` | TEXT | yes | — | JSON object: follow-up endpoint id the safety guard kept from being sent → why. |
| `truncation_reason` | TEXT | yes | — | Why this endpoint's own pass was cut short (an engine reason token); NULL when it ran to completion or the mode has no per-endpoint pass. |
| `truncation_detail` | TEXT | yes | — | What happened when this endpoint's own pass was cut short. |
| `by_phase` | TEXT | yes | — | JSON object: phase → requests at this endpoint drawn for it; NULL when none were counted. |
| `findings_by_phase` | TEXT | yes | — | JSON object: phase → raw findings at this endpoint raised by its traffic; NULL when none were counted. |
| `by_attack_family` | TEXT | yes | — | JSON object: attack family → requests at this endpoint that carried it; NULL when none did. |
| `budget_by_phase` | TEXT | yes | — | JSON object: phase → `{planned, carried_in, starved, extra, extra_run}`, the examples planned for it, those an earlier phase of the same identity left it, the identities it left with none, and those a producer's contract added on top and ran; `extra` and `extra_run` are absent in a row written before they were kept; `starved` is absent in a row written before it was kept, and reads back `[]`. NULL when the endpoint had no pass to plan. |

| `findings_llm_suspicions` | INTEGER | no | `0` | This endpoint's share of the run's `findings_llm_suspicions`. |
| `requests_shrink` | INTEGER | no | `0` | Requests shrinking or confirming a finding sent to this endpoint, apart from `requests`; the rows of a run add up to its `requests_shrink`. |
| `requests_refused` | INTEGER | yes | — | This endpoint's `requests` answered `401` or `403`, refusing their credentials (only on an endpoint that requires authentication); NULL on a row stored before version 20. |
| `contract_usage` | TEXT | yes | — | JSON object of what the endpoint's contract gave and what the run did with each item; NULL when the contract gave none. |
| `consumer_values` | TEXT | yes | — | JSON object of where a stateful consumer found its values and why some went unsent; NULL outside a stateful run. |
| `session_ending_disposition` | TEXT | yes | — | What the run did with an endpoint taken for one that ends the caller's session: `last`, `skip` or `keep` ([`ends_session`](../core/protocol/vocabularies.md#ends-session)); NULL when nobody said it does, and on a row stored before version 25. |
| `session_ending_source` | TEXT | yes | — | Who said it ends the session: `user`, `model`, or `assumed` from its name; NULL exactly when `session_ending_disposition` is. |

Constraints: `UNIQUE (run_id, analysis_endpoint_id)`; `findings_llm_suspicions` and `requests_shrink` not negative (CHECK); `requests_refused` NULL or between `0` and `requests` (CHECK); `truncation_detail` only with a
`truncation_reason`; `held_back_by` and `held_back_via` [paired](#paired-columns);
`session_ending_disposition` and `session_ending_source` each CHECK in its three values, and
both set or both NULL, enforced by the schema alone. A cancellation before the endpoint started is the run's cut, not its own.

### `findings` — `FindingRecord` { #findings }

One row per finding, confirmed or not. The record refuses a `confirmed` row without its full
reproducer: `status_code`, `minimal_payload`, `sanitized_headers` and `response_body`.

| Column | Type | Null | Default | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | no | — | Primary key, assigned by the database. |
| `run_id` | INTEGER | no | — | The run (`runs.id`). |
| `analysis_endpoint_id` | INTEGER | yes | — | The endpoint (`analysis_endpoints.id`); NULL for a finding whose stateful chain spans several endpoints. |
| `method` | TEXT | no | — | HTTP method, e.g. `GET`. |
| `path` | TEXT | no | — | URL path, e.g. `/api/v1/users`. |
| `phase` | TEXT | no | — | Generation phase: `valid`, `boundary`, `invalid`, `attack`, `mutation`, `semantic` or `transition`. |
| `invariant_violated` | TEXT | no | — | The invariant the finding violated. |
| `state` | TEXT | no | — | The finding's outcome: `confirmed`, `flaky`, `unverified` or `refuted`. |
| `status_code` | INTEGER | yes | — | HTTP status code of the failing response. |
| `minimal_payload` | TEXT | yes | — | JSON minimal reproducible payload, keyed by zone; NULL with no reproducer. |
| `sanitized_headers` | TEXT | yes | — | JSON request headers, secrets already redacted by the engine; NULL with no reproducer. |
| `response_body` | TEXT | yes | — | The failing response body; NULL with no reproducer. |
| `transition_sequence` | TEXT | yes | — | JSON request chain that built a stateful finding's state; NULL otherwise. |
| `represented_findings` | INTEGER | no | `1` | Raw findings this row stands for, itself included: its unshrunk group mates and the duplicates it absorbed. The record requires it. |
| `identity_label` | TEXT | yes | — | The identity the finding was observed under; NULL when the run declared none. It tells two findings apart only for `access_control`. |
| `rule_id` | TEXT | yes | — | The rule the finding broke, declared by the contract or intrinsic to its invariant; NULL when the engine named none. |
| `rule_description` | TEXT | yes | — | Human-readable text of `rule_id`. |
| `body_fingerprint` | TEXT | yes | — | Shape, never values, of the response body behind an unconfirmed finding; `''` when there was no body, NULL for a confirmed finding. |
| `attack_family` | TEXT | yes | — | The attack family the poisoned request carried; NULL when it carried none. |
| `poisoned_zone` | TEXT | yes | — | The zone of the field the request poisoned; NULL when it poisoned none. |
| `poisoned_field` | TEXT | yes | — | The field the request poisoned; NULL when it poisoned none. |
| `request_url` | TEXT | yes | — | The URL the request was sent to, without userinfo, query or fragment. |
| `trigger_fields` | TEXT | yes | — | JSON list of the `<zone>.<field>` addresses the reduced finding still needs. |
| `response_content_type` | TEXT | yes | — | The Content-Type the response declared; NULL when it declared none. |
| `response_headers` | TEXT | yes | — | JSON object of the response's headers, secrets already redacted by the engine. |
| `latency_ms` | REAL | yes | — | How long the response took, in milliseconds. |
| `observation` | TEXT | yes | — | JSON object of what the oracle expected and observed, where, and its marker. |
| `control` | TEXT | yes | — | JSON object of the control request the finding was judged against: its status, latency and error; NULL unless a control was sent. |
| `replay_request_recorded` | INTEGER | yes | — | Whether the trace its run recorded holds the request the finding was reported from, matched when the finding is written against the trace as a replay later reads it; NULL for a finding stored before it was kept. |
| `replay_matcher_version` | INTEGER | yes | — | The version of the trace matcher that gave `replay_request_recorded`, at least `1`; NULL exactly when that answer is. A reader whose matcher has another version treats the answer as unknown. |
| `request_origin` | TEXT | yes | — | How the request's payload was built: `drawn` by a strategy, a rule's `witness`, or `seeded` with a value the contract proposes. |
| `seed_case_id` | TEXT | yes | — | The contract's seed case the request was sent for; NULL when it was sent for none. |
| `seed_case_description` | TEXT | yes | — | What the contract says that seed case covers; NULL exactly when `seed_case_id` is. |
| `rule_basis` | TEXT | yes | — | What the cited rule rests on: `stated` or `assumed`; NULL when no producer grounded it. |
| `rule_grounds` | TEXT | yes | — | JSON object of the rest of the rule's grounds: its quote, why a rule the model called stated was taken as assumed, and where the quote is; NULL exactly when `rule_basis` is. |
| `reproducer_steps` | TEXT | yes | — | JSON list of the steps of a stateful finding's minimal sequence: each one's position in the run's trace and how it binds to the steps before it; NULL on a stateless finding. |
| `observed_payload` | TEXT | yes | — | JSON payload, keyed by zone, the first request of an unconfirmed finding's group sent, secrets already redacted by the engine; NULL on a reproduced finding, whose `minimal_payload` holds its reproducer. |
| `observed_headers` | TEXT | yes | — | JSON request headers that request carried, secrets already redacted by the engine; NULL exactly when `observed_payload` is. |
| `resend` | TEXT | yes | — | JSON object of what re-sending the finding's own request got back when it did not reproduce: its status, latency and error; on a `flaky` finding, and on an `unverified` one whose re-send was refused a permission; NULL on any other finding, and on one stored before version 29 ([resend](../core/protocol/run-detail.md#resend)). |
| `untried` | TEXT | yes | — | Why an `unverified` finding no control and no re-send explains was not retried, one of `UNTRIED_REASONS` ([values](../core/protocol/vocabularies.md#untried-reason)); NULL on any other finding, and on one stored before version 31. |

Constraints: `analysis_endpoint_id` is `ON DELETE SET NULL`. `request_origin` CHECK in its
three values and `rule_basis` CHECK in its two. Three pairs are
[paired](#paired-columns): `seed_case_id` with `seed_case_description`, `rule_basis` with
`rule_grounds`, `observed_payload` with `observed_headers`. Every column from
`request_origin` on is NULL in a row written before it existed. `phase` and `state` are free
text: the engine owns those vocabularies, and storage does not CHECK them. Neither a finding's
category nor its severity is stored: both are fixed per invariant by the engine's registry and
derived when the finding is read
([ADR-148](../specforge-engine/adr/findings.md#adr-148)). The ten evidence columns, from
`attack_family` to `control`, are NULL in a row written before they existed.

### `run_producer_exclusions` — `RunProducerExclusionRecord` { #run_producer_exclusions }

One row per endpoint whose produced contract the run could not use: a `schema_only` one stayed
targeted without its contract; a `withheld` one, written only by a core older than protocol
`0.1.18`, was never fuzzed as a target, because its contract declared a risk flag and could not be
used. It is a fact about the run, not about the endpoint
catalog.

| Column | Type | Null | Default | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | no | — | Primary key, assigned by the database. |
| `run_id` | INTEGER | no | — | The run (`runs.id`). |
| `method` | TEXT | no | — | HTTP method, e.g. `GET`. |
| `path` | TEXT | no | — | URL path, e.g. `/api/v1/users`. |
| `reason` | TEXT | no | — | Why the producer's contract was dropped for this endpoint. |
| `disposition` | TEXT | no | — | What the run did with the endpoint: `schema_only` or `withheld`. |

Constraints: `disposition` CHECK in its [two values](#closed-vocabularies).

### `run_producer_notes` — `RunProducerNoteRecord` { #run_producer_notes }

What the run's producer lost or retried on the way to one endpoint's contract: a
re-ask, a rule or seed case dropped from the model's answer, a pruned rule,
transition or seed case value, a keyword the fusion dropped. One row per note,
written with the run in the same transaction. The core reads them back as the
run's [`producer_notes`](../core/protocol/run-detail.md#producer-notes).

| Column | Type | Null | Default | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | no | — | Primary key, assigned by the database; the order the notes were stored in. |
| `run_id` | INTEGER | no | — | The run (`runs.id`). |
| `method` | TEXT | no | — | HTTP method, e.g. `GET`. |
| `path` | TEXT | no | — | URL path, e.g. `/api/v1/users`. |
| `kind` | TEXT | no | — | What happened, one of the [seventeen kinds](#closed-vocabularies). |
| `subject` | TEXT | no | — | What was lost: a model's answer, a rule, a field, a keyword. |
| `detail` | TEXT | no | — | Why it was lost. |
| `from_cache` | INTEGER | no | `0` | `1` when the note came with a contract served from the cache. |

Constraints: `run_id` is `ON DELETE CASCADE`; `kind` CHECK in its
[seventeen values](#closed-vocabularies); `from_cache` CHECK in `0`/`1`. An index on
`run_id` serves a run's lookup.

### `run_identity_sessions` — `RunIdentitySessionRecord` { #run_identity_sessions }

What each valid identity's credential went through over a run: one row per identity, in the
order the run declared them, written with the run in the same transaction. No credential value
is kept, and endpoints are the engine's `{METHOD}:{path}` ids. The core reads them back as the
run's [`identities`](../core/protocol/vocabularies.md#run-identities).

| Column | Type | Null | Default | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | no | — | Primary key, assigned by the database; the order the identities were declared in. |
| `run_id` | INTEGER | no | — | The run (`runs.id`). |
| `label` | TEXT | no | — | The identity's label, unique within the run. |
| `standing` | TEXT | no | — | What the check before the run found: `accepted` or `unchecked`. |
| `unchecked_reason` | TEXT | yes | — | Why the credential went in unchecked: `no_witness`, `no_credentials` or `target_unanswered`; NULL exactly when `standing` is `accepted`. |
| `witness_endpoint_id` | TEXT | yes | — | The endpoint of the identity's witness as it stood at the end of the run; NULL without one. |
| `retired` | INTEGER | no | `0` | `1` when the run retired the identity. |
| `suspect_endpoint_id` | TEXT | yes | — | The operation suspected of ending its session; NULL when none is suspected. |
| `suspect_identity` | TEXT | yes | — | The identity that sent the suspect; NULL exactly when `suspect_endpoint_id` is. |
| `suspect_marked` | INTEGER | no | `0` | `1` when the suspect was already known to end the session. |
| `renewals` | INTEGER | no | `0` | Times the run logged the identity in again. |
| `session_requests` | INTEGER | no | `0` | Requests sent under it to check its credential, never counted as the run's. |

Constraints: `UNIQUE (run_id, label)`; `run_id` is `ON DELETE CASCADE`; `standing` CHECK in
`IDENTITY_STANDINGS` and `unchecked_reason` in `UNCHECKED_REASONS`, both also checked by
`create()` ([closed vocabularies](#closed-vocabularies)); `unchecked_reason` NULL exactly when
`standing` is `accepted`, `suspect_identity` NULL exactly when `suspect_endpoint_id` is,
`retired` and `suspect_marked` in `0`/`1`, and both counts not negative (CHECK). An index on
`run_id` serves a run's lookup. The table exists from version 24.

### `replay_defect_verdicts` — `ReplayDefectVerdictRecord` { #replay_defect_verdicts }

What a replay concluded about each defect the recorded run confirmed: one row per
confirmed finding of the analysis's original run, written with the replay's run in the
same transaction. The core reads them back as `get_run`'s
[`replay`](../core/protocol/run-detail.md#replay), and `compare_runs` against the replay
reads them instead of its report.

| Column | Type | Null | Default | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | no | — | Primary key, assigned by the database; the order the replay stored its verdicts in. |
| `run_id` | INTEGER | no | — | The replay (`runs.id`). |
| `finding_id` | INTEGER | no | — | The confirmed finding of the recorded run it rules on (`findings.id`). |
| `verdict` | TEXT | no | — | The replay's [verdict](../core/protocol/vocabularies.md#replay-verdicts): `present`, `possibly_resolved` or `inconclusive`. |
| `inconclusive_reason` | TEXT | yes | NULL | Why the verdict is `inconclusive`, one of the nine values of `REPLAY_INCONCLUSIVE_REASONS` ([inconclusive reason](../core/protocol/vocabularies.md#inconclusive-reason)); NULL for any other verdict, and on a row stored before version 27. |

Constraints: `UNIQUE (run_id, finding_id)`; both foreign keys `ON DELETE CASCADE`;
`verdict` CHECK in the three values of `REPLAY_VERDICTS`, enforced by the schema alone;
`inconclusive_reason` CHECK in the values of `REPLAY_INCONCLUSIVE_REASONS`, and set only
when `verdict` is `inconclusive`, enforced by the schema alone. An
index on `finding_id` serves a finding's lookup.

### `artifacts` — `ArtifactRecord` { #artifacts }

The index of the files on disk: recipe files at the analysis level (the execution trace),
report files at the run level. The file is written before its row ([ADR-082](adr/artifacts.md#adr-082)).

| Column | Type | Null | Default | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | no | — | Primary key, assigned by the database. |
| `analysis_id` | INTEGER | yes | — | The analysis (`analyses.id`), for an analysis-level artifact. |
| `run_id` | INTEGER | yes | — | The run (`runs.id`), for a run-level artifact. |
| `kind` | TEXT | no | — | Free-text artifact kind, e.g. `execution_trace` or `report_html`. |
| `path` | TEXT | no | — | Filesystem path of the file. |
| `sha256` | TEXT | no | — | SHA-256 of the logical, uncompressed content. |
| `size_bytes` | INTEGER | no | — | Bytes on disk: the compressed size once compressed. |
| `critical` | INTEGER | no | `0` | `1` when losing the artifact breaks reproducibility. |
| `compressed` | INTEGER | no | `0` | `1` when the file is stored gzipped; set by retention, never by the producer. |

Constraints: exactly one of `analysis_id` and `run_id` is set ([paired](#paired-columns)).

### `inferred_contracts` — `InferredContractRecord` { #inferred_contracts }

The cache of LLM-inferred endpoint contracts: one row per prompt input, kept as the inference
returned it, before it is fused over the OpenAPI base. A later inference over unchanged code
reuses the row instead of calling the model again. The key is content, so the table is global
to the store: the same handler in two projects shares its entry.

| Column | Type | Null | Default | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | no | — | Primary key, assigned by the database; a replaced entry gets a new one. |
| `cache_key` | TEXT | no | — | Content key of everything that shapes the prompt (core builds it as a SHA-256 digest of the endpoint, its code context, the agent profile, the kernel version and the prompt identity); the lookup key. |
| `method` | TEXT | no | — | HTTP method, e.g. `GET`. |
| `path_url` | TEXT | no | — | URL path, e.g. `/api/v1/users`. |
| `agent_profile` | TEXT | no | — | The agent profile the inference ran under. |
| `primary_model` | TEXT | no | — | The model the inference asked first. |
| `answering_model` | TEXT | yes | — | The model that actually answered; NULL when unreported. |
| `kernel_version` | TEXT | yes | — | Version of the contracts kernel (`specforge-contracts`) that shaped the contract. |
| `prompt_fingerprint` | TEXT | no | — | Serialized JSON identity of the prompt the contract answers; it is part of what `cache_key` digests. |
| `contract_json` | TEXT | no | — | JSON of the inferred `EndpointContract`. |
| `input_tokens` | INTEGER | no | — | Prompt tokens the inference consumed. |
| `output_tokens` | INTEGER | no | — | Completion tokens the inference produced. |
| `cost_usd` | REAL | yes | — | Cost of the inference, in US dollars; NULL when the model is unpriced. |
| `created_at` | DATETIME | yes | `CURRENT_TIMESTAMP` | When the inference behind this row ran; set by the database. |
| `notes_json` | TEXT | yes | — | JSON list of the notes the inference left with its contract, served again with it, so a run the cache answers still lists them in `run_producer_notes` with `from_cache` set; NULL for an entry stored before they were kept, whose notes are unknown. |

Constraints: `UNIQUE (cache_key)`; token counts and `cost_usd` not negative (CHECK). No
foreign key in or out: deleting a project, an analysis or a run never touches the table, and
neither does retention. `InferredContractsRepository.put()` writes by replacement: an entry
under the same `cache_key` is deleted and a new row inserted, with a new `id` and a new
`created_at` ([put replaces](repositories.md#put-replaces)). How the key is built and when an
entry is reused is the caller's rule: the rows come from core's inference contract producer,
which replaces an entry on a refresh, or when the current kernel cannot parse it.

### `user_presets` — `UserPresetRecord` { #user_presets }

The presets a user saved, one row per preset by its unique name. Like the contract cache, the
table is global to the store, so every project of the user sees the same presets.

| Column | Type | Null | Default | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INTEGER | no | — | Primary key, assigned by the database. |
| `name` | TEXT | no | — | The preset's unique name, 1 to 48 characters. |
| `label` | TEXT | no | — | The name a user reads, 1 to 60 characters. |
| `summary` | TEXT | no | `''` | What the preset is for, up to 200 characters; empty when untold. |
| `runs_json` | TEXT | no | — | JSON array of the preset's runs, validated by the core. |
| `created_at` | TEXT | no | `CURRENT_TIMESTAMP` | When the preset was first saved; set by the database. |
| `updated_at` | TEXT | no | `CURRENT_TIMESTAMP` | When it was last saved; set by the database on insert, and by `replace()` on every overwrite. |

Constraints: `UNIQUE (name)`; the length caps above, which match the core's, and `runs_json` a
JSON array (CHECK). No foreign key in or out, and retention never touches it.
`UserPresetsRepository.create()` raises `DuplicateRowError` on a name already taken;
`replace()` overwrites `label`, `summary` and `runs_json` and keeps `created_at`
([saved presets](repositories.md#user-presets)). What a preset means to a client is on
[Saved presets](../core/protocol/presets.md).

## Value objects { #value-objects }

| Record | Fields | Used for |
| --- | --- | --- |
| `LatencyRecord` | `count` (int, default `0`); `min_ms`, `max_ms`, `mean_ms`, `p50_ms`, `p95_ms`, `p99_ms` (float, default `0.0`) | An endpoint's latency distribution in milliseconds, percentiles by nearest rank; stored as the `latency_*` columns of `run_endpoint_stats`. |
| `ProducedContractRecord` | `method`, `path`, `contract_json` | The read projection `uow.analysis_endpoint_contracts.list_by_analysis()` returns, ordered by (method, path); it has no id. |
| `RunFilter` | `status`, `executed_since` (a date), `endpoint_path`, `limit` (at least 1) | Narrows `uow.runs.list_by_analysis()`. Every field is optional and additive: an exact status, runs executed on or after a UTC calendar date, runs with stats for an endpoint path, a cap on the count. |

The retention outcomes (`ReclaimOutcome`, `OrphanScan`, `CollectOutcome`) are described with
[retention](artifacts.md#retention).

## Closed vocabularies { #closed-vocabularies }

Eight columns accept only a closed set of values. Each set is exported from `storage` as a
tuple and enforced twice: by a CHECK in the schema, and by the repository's `create()`, which
raises a typed error before the INSERT ([ADR-080](adr/repositories.md#adr-080)).

| Column | Tuple | Values | Rejected with |
| --- | --- | --- | --- |
| `runs.status` | `RUN_STATUSES` | `completed`, `truncated`, `aborted`, `cancelled`, `safety_breached` | `InvalidRunStatusError` |
| `runs.oracle_scope` | `ORACLE_SCOPES` | `contract`, `contract_free` | `InvalidOracleScopeError` |
| `analysis_endpoints.disposition` | `ENDPOINT_DISPOSITIONS` | `targeted`, `excluded`, `filtered`, `reached_by_transition` | `InvalidDispositionError` |
| `run_producer_exclusions.disposition` | `PRODUCER_EXCLUSION_DISPOSITIONS` | `schema_only`, `withheld` | `InvalidDispositionError` |
| `run_producer_notes.kind` | `PRODUCER_NOTE_KINDS` | `reasked`, `invalid_rule`, `unknown_field`, `unbound_bundle`, `unfollowable`, `undeclared_echo`, `incoherent_keyword`, `superseded_by_enum`, `invalid_seed_case`, `path_parameter`, `empty_seed_case`, `assumed_over_declared`, `unverified_quote`, `contradicted_by_spec`, `declared_login_unseeded`, `unresolved_rule`, `contradicted_by_its_rule`, `union_refinement_dropped` | `InvalidProducerNoteKindError` |
| `run_identity_sessions.standing` | `IDENTITY_STANDINGS` | `accepted`, `unchecked` | `InvalidIdentityStandingError` |
| `run_identity_sessions.unchecked_reason` (when set) | `UNCHECKED_REASONS` | `no_witness`, `no_credentials`, `target_unanswered` | `InvalidUncheckedReasonError` |
| `findings.rule_basis` (when set) | `RULE_BASES` | `stated`, `assumed` | `InvalidRuleBasisError` |

`findings.request_origin` takes the three values of `REQUEST_ORIGINS` (`drawn`, `witness`,
`seeded`), enforced by the schema's CHECK alone, as `replay_defect_verdicts.verdict` is. So
are `run_endpoint_stats.session_ending_disposition`, in the values of `SESSION_DISPOSITIONS`
(`last`, `skip`, `keep`), and `session_ending_source`, in those of `SESSION_ENDING_SOURCES`
(`user`, `model`, `assumed`); `run_endpoint_stats.tenant_probe_skipped`, in those of
`TENANT_PROBE_SKIPS`; and `findings.untried`, in those of `UNTRIED_REASONS`.

What each value means to a reader: [run status](../core/protocol/vocabularies.md#run-status),
[oracle scope](../core/protocol/vocabularies.md#oracle-scope), [coverage](../core/protocol/vocabularies.md#coverage),
[producer exclusion disposition](../core/protocol/vocabularies.md#producer-exclusion-disposition),
[producer note kind](../core/protocol/vocabularies.md#producer-note-kind),
[grounds](../core/protocol/run-detail.md#grounds),
[identity standing](../core/protocol/vocabularies.md#identity-standing),
[unchecked reason](../core/protocol/vocabularies.md#unchecked-reason),
[ends session](../core/protocol/vocabularies.md#ends-session).

## Paired columns { #paired-columns }

Some columns only make sense together. A CHECK keeps each pair consistent, and the writer checks
it first so the caller gets a typed error naming the values ([ADR-079](adr/repositories.md#adr-079)).

| Table | Rule | Rejected with |
| --- | --- | --- |
| `runs` | `truncation_reason` and `truncation_endpoint_id` are both set or both NULL, except that reason `flaky_generation` takes no endpoint. | `IncompleteTruncationError` |
| `runs` | `truncation_detail` and `target_down_verdict` qualify a cut: set only with a `truncation_reason`. | `TruncationQualifierWithoutReasonError` |
| `run_endpoint_stats` | `truncation_detail` is set only with a `truncation_reason`. | `TruncationQualifierWithoutReasonError` |
| `run_endpoint_stats` | `held_back_by` and `held_back_via` are both set or both NULL. | `IncompleteHoldError` |
| `analysis_endpoints` | `exclusion_reason` is set exactly when `disposition` is `excluded`. | `IncompleteExclusionError` |
| `artifacts` | Exactly one of `analysis_id` and `run_id` is set. | `InvalidArtifactLevelError`, raised by `save_artifact` before any file is written |
| `findings` | `seed_case_id` and `seed_case_description`, `rule_basis` and `rule_grounds`, `observed_payload` and `observed_headers`: each pair both set or both NULL. | pydantic's `ValidationError`, raised when the `FindingRecord` is built |

## Schema version { #schema-version }

The tables above are what the latest migration leaves. SQLite's `user_version`
records the version a file is at, and opening an engine runs the scripts it is
missing; a file from a newer release is refused with `SchemaTooNewError`. See
[Schema versions and migrations](migrations.md).
