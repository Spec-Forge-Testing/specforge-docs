# Spec Forge Engine — API reference

Everything `specforge_engine` exposes, and nothing else. Every name below is
importable from the package root; anything reached through a deeper module
path is internal and may change without notice
([ADR-014](adr/api.md#adr-014)). The tables mirror the package's `__all__`, a
frozen list a test enforces: adding or removing an export fails the suite by
name.

For how the stages work inside, see [Architecture](architecture.md) and
[Data flow](data-flow.md); for why they are shaped that way, the
[decision records](adr/index.md).

```python
from specforge_engine import (
    compile_strategies, run,
    CompilerInput, EndpointSpec, RequestZones, BodySpec,
    BaseStrategyContract, HackerStrategyContract,
    ExecutionConfig, Identity, ExecutionMode, Strategy, StrategyProfile,
    CompilationOutcome, EngineRunResult, RunStatus,
    Finding, ConfirmedFinding, FlakyFinding, UnverifiedFinding, RefutedFinding,
    CrashReport, ViolatedRule,
)
```

## Entry points

### `compile_strategies(compiler_input) -> CompilationOutcome`

Validated contracts to executable strategies, for every endpoint of the input.
Endpoints that cannot be compiled are reported as `EndpointExclusion`s on the
outcome; the ones that can are the `EngineInput`. Named so that it does not
hide the builtin `compile`.

**Raises** `PolicyError` when the input itself is malformed for the chosen
`Strategy`, or when that strategy's profile opts into an oracle that is unknown
or not opt-in; a per-endpoint compile failure is an exclusion, not an exception.

### `run(engine_input, config, *, mode=ExecutionMode.STATELESS, options=None, cancellation=NULL_TOKEN, observer=NULL_OBSERVER, secrets=None) -> EngineRunResult`

Execute an `EngineInput` against the API at `config.base_url` in one
`ExecutionMode` (a member or its string). `options` is validated against the
selected runner's options type; `None` means that mode's defaults, and a mode
whose options carry a required field — replay's trace — raises before any
request is sent.

`secrets` is an optional `SecretLedger` that follows every credential the run's
logins are issued and every secret they send, for a caller that must blank them
out of what it reads beside the run, such as a server log
([Secrets a run knows](run-secrets.md#server-log)).

`cancellation` is a `CancellationToken` the run polls between units of work to
stop cooperatively; `observer` is a `RunObserver` that receives every progress
event. Both are keyword-only and default to a Null Object, so a run nobody stops
and nobody watches pays nothing for either. What they are and how they behave is
in [Progress and cancellation](progress-and-cancellation.md).

**Raises** `EngineError` for an unknown mode or a violated execution
invariant, `StatefulLinkError` when a state link cannot be honored,
`IdentityRejectedError` when the target refuses an identity's credential or login
before the first request.

## Input DTOs (the orchestrator builds these)

| Name | One line |
|---|---|
| `CompilerInput` | the endpoints plus a single global `strategy` (default `Strategy.DEFAULT`), and the `withheld` ones |
| `WithheldEndpoint` | an endpoint its caller keeps out of the run: `method`, `path_url`, `risk`, `reason`; compiled into an exclusion whose risk still vetoes its route |
| `EndpointSpec` | one endpoint: identity, zones, and its endpoint-level controls |
| `RequestZones` | the request zones of an `EndpointSpec`: `path`, `query` and `header` as `ParamMap`s, and `body` as a `BodySpec` or `None` |
| `BodySpec` | the declared body: `media_type`, `required` (default `False`) and the `root` contract; `fields` is the root's properties (empty when the root is not an object) and `drawn_fields` what a body draw fills — its fields, or the root alone under `$`. A required body makes its root required ([Requests](requests.md#the-body)) |
| `BaseStrategyContract` | per-value generation knobs, JSON Schema aliases |
| `HackerStrategyContract` | subclass adding the field's attack families (`attack_profiles`) and payload-variant toggles |
| `ResponseContract` | expected `content_type` and `body_schema` for a status |
| `EndpointRisk` | kernel semantic DTO: criticality, sensitivity, risk score |
| `EndpointAttack` | kernel semantic DTO: focus and sensitive fields, aggressiveness, mutation depth, and per-field hints carrying attack families |
| `EndpointAccess` | kernel semantic DTO: the access `policy`; for `owner_only`, the `owner_bundle` it consumes; for `role_only`, the `required_roles`, any one of which admits a caller |
| `EndpointBudgetContract` | adaptive example budget; engine-only |
| `StateLinkContract`, `StateProduction`, `StateConsumption`, `TransitionInvariant` | stateful links |
| `StateReference`, `StateListing` | what a `stateless` run's [revisits](execution-modes.md#revisits) read: a top-level body field naming a resource the run creates (`bundle`, `target_field`), and the key each item of a listing carries for the read of one item (`bundle`, `items_field`, `key_field`, `target_field`); in `StateLinkContract.references` and `.listings`, never consumptions nor productions |

## Output DTOs (the orchestrator consumes and serializes these)

Field names of this family are stable: they are persisted as columns.

| Name | One line |
|---|---|
| `CompilationOutcome` | Result: `engine_input` + `exclusions` |
| `EndpointExclusion` | one rejected or withheld endpoint with its `reason` |
| `EngineInput`, `CompiledExecutionEndpoint`, `CompiledEndpointStrategies` | the executable compile output; `CompiledEndpointStrategies` holds one compiled part per zone (`body` a `CompiledBody`), the `generation_plan`, and the `poisoning_phases` its contract type poisons; `CompiledExecutionEndpoint.optional_oracles` names the opt-in oracles its strategy turns on |
| `EngineRunResult` | `findings` + `status` + `stats` + `trace` + optional `fidelity` + `exchanges` (a replay that asked to capture them) |
| `Finding` | the discriminated union of `ConfirmedFinding`, `FlakyFinding`, `UnverifiedFinding`, `RefutedFinding` on `state` |
| `ConfirmedFinding` | a settled reproducer: carries its `report` |
| `LlmSuspicionFinding` | a settled reproducer whose cited rule rests on what the model assumed: carries its `report`, counted in `findings_llm_suspicions`, never as a defect ([ADR-202](adr/findings.md#adr-202)) |
| `RuleGrounds`, `GroundsDowngrade` | what a producer's rule rests on (`basis`, `quote`, `downgraded`, `origin`), carried from the contract to each `CrashReport` that cites the rule as `grounds` |
| `FlakyFinding`, `UnverifiedFinding` | a settled group: its `signature` and how many raw `occurrences` it stands for; `resend` (`ResendEvidence`: `status_code`, `latency_ms`, `error`) what its re-send got back when it did not reproduce, or was refused a permission; an `UnverifiedFinding`'s `untried` (`UntriedReason`) why it was not retried, set only without a `control` or a `resend` |
| `RefutedFinding` | a group a control request showed is not a defect: its `signature`, `occurrences`, `first_seen` and the `control` that refuted it |
| `RunStats`, `EndpointStats`, `LatencyStats` | run, endpoint and latency counters — `EndpointStats.unprobed_reason` names why a targeted endpoint drew no requests, and `tenant_probe_skipped` (`TenantProbeSkip`: `no_tenant_pair`, `resource_unprovisioned`) why `auth` crossed one without its probe from another tenant |
| `LoadStepStats` | one concurrency-ladder step on an endpoint's `load_profile`: its `concurrency`, measured `latency`, `degraded` verdict (`None` when unjudged) and, when the step was measured twice to confirm a degradation, the second window as `remeasured` |
| `UnprobedReason` | why the auth mode crossed nothing, or resilience sent nothing, at a targeted endpoint: `declared_public` or `access_undeclared` (by design), `owner_producer_missing`, `owner_chain_cyclic`, `owner_resource_unprovisioned`, `required_role_unheld`, `required_attribute_unheld`, `owner_identity_missing` or `link_target_reserved` (a precondition the run could not meet), and why a `stateful` run never sent it: `rule_never_drawn` or one of the `link_*` reasons (`link_value_never_produced`, `link_producer_missing`, `link_chain_cyclic`, `link_producer_cut_off`, `link_value_other_identity`) — each one in [Execution modes](execution-modes.md#auth) —, or why a `stateful` run that was not cut short never sent an endpoint: `link_value_never_produced` or `rule_never_drawn` |
| `CrashReport`, `InvariantViolation` | a confirmed finding's reproducer and the invariant it broke — its `response_body` has sensitive field values redacted to `***` by name |
| `ViolatedRule` | the rule a `CrashReport` broke (`id` + `description`) — declared by the contract for a `semantic_property` / `access_control` finding, the accepted field (`<zone>.<path>`, such as `query.limit`, `body.user.email` or `body.$`) for an `input_validation` finding, or intrinsic to the invariant for every other one |
| `keyed_identity(invariant, identity_label) -> str \| None` | the identity that tells two findings of `invariant` apart: the label for `access_control`, `None` for every other invariant ([ADR-106](adr/engine.md#adr-106)) |
| `ExecutionTrace`, `TracedRequest`, `TruncationRecord` | the replayable record; a `TracedRequest` records the request's intent as `phase`, `poisoned_zone`, `poisoned_field` (a nested field by its spelled path) and `poisoned_family` (the one field with a default, `None`), and its body with `media_type` and `file_fields` |
| `ResponseDivergence`, `ReplayFidelity` | the replay comparison |
| `ReplayedExchange` | one replayed request and its answer, redacted like a finding's evidence, on `EngineRunResult.exchanges` when the replay asked for it |
| `ReplayReadiness` | the outcome of `validate_replayable` |

## Runtime and per-mode options

| Name | One line |
|---|---|
| `ExecutionConfig` | global runtime: `base_url` (required; an `http`/`https` URL naming a host, with a port from 1 to 65535 when it writes one, and no `@` in its fragment), timeouts, concurrency, headers, identities. `valid_identities` and `invalid_identities` are derived views that split `identities` by credential kind; every mode rotates through `valid_identities`, and `first_valid_identity` is the one a mode that sends under a single identity uses |
| `Identity` | one caller identity: a `label`, its credential `headers`, an optional `role` (never empty) that a `role_only` endpoint and the tenant probe read (`None` never satisfies a required role), a `credential` (`CredentialKind`, default `VALID`), an optional `tenant` (never empty) naming the organization it belongs to, which only the auth mode reads, in its `owner_only` crossing and its [tenant probe](tenant-isolation.md) of an `authenticated` endpoint, or `all_tenants` (default `False`) for one acting in every tenant, never both; `attributes`, the facts it holds besides its role, each read trimmed, lower-cased and without one leading `is_` or `has_`, none blank nor repeated, which a `role_only` policy requiring attributes reads ([Execution modes](execution-modes.md#required-attributes)); and an optional `login` (`LoginRecipe`), how the run obtains its credential; only a valid identity may declare one, and its `headers` may not hold the header the login fills |
| `LoginRecipe` *(in `models.runtime`)* | how an identity's credential is issued: `method`, `path`, `body`, `media_type`, `token_at` or `token_cookie`, `send_as` ([Identities and sessions](sessions.md#login)) |
| `StatelessOptions`, `StatefulOptions`, `PerformanceOptions`, `ReplayOptions` | passed to `run(options=...)` per mode |
| `ExchangeCapture` | the value of `ReplayOptions.capture`: the `sensitive_fields` to redact in each captured exchange |
| `ConcurrencyLadder` | the value of `PerformanceOptions.concurrency_ladder`: strictly increasing `steps` plus the degradation `tolerance` (frozen) |

## Sessions and secrets

How a run checks, watches and renews each identity's credential, and what it does
with the operations that end a session ([Identities and sessions](sessions.md),
[Operations that end the session](session-endings.md),
[Secrets a run knows](run-secrets.md)).

| Name | One line |
|---|---|
| `SessionEnding` | an endpoint's `disposition` (`SessionDisposition`) and `source` (`SessionEndingSource`), on `EndpointSpec`, `WithheldEndpoint`, `CompiledExecutionEndpoint` and `EndpointStats` as `session_ending`; `None` when nobody said the endpoint ends the session |
| `SessionDisposition` | `LAST` / `SKIP` / `KEEP` |
| `SessionEndingSource` | `USER` / `MODEL` / `ASSUMED` |
| `SkippedOperation` | an operation outside the selection the project asked to skip, on `CompilerInput.skipped`: guarded against, never compiled nor reported |
| `check_identities(candidates, config, *, cancellation=NULL_TOKEN) -> tuple[IdentityCheck, ...]` | log every valid identity that declares a login in and check every credential over a client of its own; raises `IdentityRejectedError` |
| `CredentialWitnessCandidate` | an endpoint as read to choose a witness: `method`, `path_url`, `endpoint_id`, `requires_authentication`, `takes_inputs`, `ends_session`, `base_url` |
| `IdentityCheck`, `IdentityStanding`, `UncheckedReason` | what a check found: `ACCEPTED` on a witness, or `UNCHECKED` with `NO_WITNESS` / `NO_CREDENTIALS` / `TARGET_UNANSWERED` |
| `IdentityRejectionCause` | `CREDENTIAL_REFUSED` / `LOGIN_REFUSED` / `LOGIN_TOKEN_MISSING` / `LOGIN_UNANSWERED` |
| `IdentitySessionStats` | one identity's session over the run, on `RunStats.identities` ([the fields](sessions.md#report)) |
| `CredentialLost`, `CredentialOutcome` | the `credential_lost` event: `identity`, `outcome` (`RETIRED` / `RENEWED`), `suspect_endpoint_id`, `suspect_identity` |
| `SessionRenewal` *(in `models.runtime`)* | a renewal the run made, `identity_label` and `at_ms`, on `ExecutionTrace.session_renewals` |
| `SecretLedger` | follows the secrets of every run it is handed to; `values` reads them, its `repr` shows only how many runs it follows |
| `secret_reference(label, path)`, `with_secret_references(label, body)` | the reference to a login's secret, and a login body with every secret value replaced by its reference |
| `held_reasons_allowing_side_effects(mode)` | the holds a mode still applies to a run given `allow_side_effects`: `skipped_by_project` among them |
| `request_url(base_url, path)` | the URL a request to `path` goes to on `base_url`, as the transport composes it |

## Strategies and runner traits

What a strategy decides and what each runner takes from it
([Strategies and runner traits](strategies.md)).

| Name | One line |
|---|---|
| `Strategy` | the strategy a compile runs under: `DEFAULT` / `SECURITY` / `CONFORMANCE` / `SMOKE` / `EXPOSURE`, valued by their wire spellings (global on `CompilerInput`) |
| `StrategyProfile` | what one strategy decides: `phase_split`, `allowed_fields_by_type`, `contract_type`, `allow_contract_subclasses`, `text`, `default_max_examples`, `optional_oracles`, `attack_families`, `omits_read_only`, and the derived `promotes_attack_hints` |
| `profile_for(strategy) -> StrategyProfile` | the registered profile, or `PolicyError` when none is |
| `registered_strategies() -> frozenset[Strategy]` | the strategies with a profile registered |
| `RunnerTraits` | what one runner variant takes from a plan and what it judges: `consumes`, `honors_examples_per_endpoint`, `examples_cap`, `reports_oracle_verdicts`, `reports_natively`, `supplies`, `text`, `selected_by_option`, `requires`, and the derived `judges_opt_in_oracles` |
| `PlanPhases` | `ALL`: the `consumes` of a runner that takes every phase the strategy plans |
| `RunPrecondition` | what a run must be given before a variant can verify anything: `IDENTITIES` (identities to send its requests as), `DECLARED_ACCESS` (a producer's contract declaring the endpoints' access policies) |
| `runner_traits()` | the `RunnerTraits` of every variant of every registered runner, keyed by `(mode, variant)` |
| `runner_traits_for(mode, options) -> RunnerTraits` | the traits of the variant a run in that mode, with those options resolved, takes |

What each runner variant can report, and who meets what an oracle needs
([What a run can find](reportable-invariants.md)).

| Name | One line |
|---|---|
| `OracleNeed` | what a response must come with before an oracle can judge it: `contract`, `semantic_properties`, `opt_in`, `poisoned_field`, `out_of_schema_field`, `rule_witness`, `attack_phase`, `reflecting_attack`, `chaos_expectation`, `access_expectation`, `admitted_caller`, `latency_sla` |
| `NeedSupplier` | who meets a need: `runner`, `strategy`, `producer`, `request` |
| `NEED_SUPPLIERS` | `OracleNeed → NeedSupplier`, one row per need |
| `OracleNeeds` *(in `models.runtime`)* | what an oracle registration needs, as alternatives: `all_of(*needs)` for one, `x | y` for either, `x & y` for both, `requires(need)` when every alternative waits on it; `NO_NEEDS` judges every response |
| `ReportableInvariants` | frozen `(always, by_need)`: what a variant reports whatever the run, and what it adds once one need is met; an invariant two needs open is under each |
| `reportable_for(traits) -> ReportableInvariants` | what a variant with those traits can report, against the oracles registered now |
| `strategy_supplies(profile) -> frozenset[OracleNeed]` | the needs a strategy's plan and its oracles meet |

The words a client shows for each term ([Labels and summaries](strategies.md#labels-and-summaries)).

| Name | One line |
|---|---|
| `TermText` | frozen `(label, summary)` |
| `mode_texts()` | the text of every registered mode, its runner's `text`; a variant's is its `RunnerTraits.text`, a strategy's its `StrategyProfile.text` |
| `PHASE_TEXTS` | the text of every generation phase |
| `ATTACK_FAMILY_TEXTS` | the text of every `AttackFamily` |
| `CATEGORY_TEXTS` | the text of every `FindingCategory`, in declaration order: what kind of defect it holds |
| `SEVERITY_TEXTS` | the text of every `Severity`, most severe first: what defects it holds |
| `INVARIANT_SUMMARIES` | one sentence per invariant on what a finding of it means |

## Cancellation and progress

The two signals a caller may wire into `run`, and the events an observer receives.
See [Progress and cancellation](progress-and-cancellation.md) for how they behave.

| Name | One line |
|---|---|
| `CancellationSource` | the write side a caller holds: `cancel()` stops the run, `.token` is the read-only view it passes to `run(cancellation=...)` |
| `CancellationToken` | the read side the run polls: a Protocol with one read-only `cancelled` property that never raises |
| `RunObserver` | the observer Protocol: a single `on_event(event)` receiving every `RunEvent` |
| `RunEvent` | the discriminated union of the ten event classes, on `kind` |
| `EventKind` | the `StrEnum` discriminator, one member per event class |
| `RunStarted` | `started`: the run began fuzzing `endpoints` many endpoints |
| `EndpointStarted` | `endpoint_started`: `endpoint_id`, 1-based `index`, `total` |
| `PhaseStarted` | `phase_started`: `endpoint_id`, `phase` |
| `ProgressTick` | `tick`: absolute `elapsed_s`, `sent`, `total`, `findings`; `passes`, `max_passes` in a stateful run; `stage`, `signatures_done`, `signatures_total` in a stateless or performance run |
| `RunStage` | a tick's `stage`: `GENERATING` while the run explores, `CONFIRMING` while it re-sends each finding signature to confirm and shrink it |
| `FindingObserved` | `finding`: the confirmed `report`, read as `endpoint_id`, `status_code`, `invariant`, `phase` |
| `InfraFailure` | `infra_failure`: `endpoint_id`, `reason`, `streak`, `limit` |
| `TargetDown` | `target_down`: `base_url`, `verdict` (`TargetDownVerdict`) |
| `CredentialLost` | `credential_lost`: `identity`, `outcome`, `suspect_endpoint_id`, `suspect_identity` ([Identities and sessions](sessions.md#watch)) |
| `RunTruncated` | `truncated`: `endpoint_id`, `reason` |
| `RunFinished` | `finished`: the terminal `status` |
| `TargetDownVerdict` | how a run decided the target is down: `LIVENESS_PROBE_FAILED` / `CIRCUIT_BREAKERS_OPEN` |

## Enums (only those a consumer touches)

| Name | One line |
|---|---|
| `ExecutionMode` | `STATELESS` / `STATEFUL` / `REPLAY` / `PERFORMANCE` / `RESILIENCE` / `AUTH` |
| `RunStatus` | a run's terminal outcome: `COMPLETED` / `TRUNCATED` / `ABORTED` / `CANCELLED` |
| `FindingState` | a finding's settled state: `CONFIRMED` / `LLM_SUSPICION` / `FLAKY` / `UNVERIFIED` / `REFUTED` |
| `ErrorCategory` | the outcome category of one request |
| `TruncationReason` | why a run, or one endpoint, was cut short (includes `TARGET_DOWN`, `INFRASTRUCTURE_ABORT`, `CANCELLED`, `ENGINE_FAILURE` for an endpoint the engine itself failed on and isolated, `CREDENTIALS_LOST` for a run whose every identity lost its credential, and `ENDPOINT_UNRESPONSIVE` for an endpoint whose minimal valid request timed out twice at a live target) |
| `InvariantViolation` | the invariant a finding broke (includes `INPUT_VALIDATION`: a 2xx accepted the poisoned field outside its declared schema; and the security invariants `INFORMATION_DISCLOSURE`, `SENSITIVE_DATA_EXPOSURE`, `REFLECTED_PAYLOAD`, `MASS_ASSIGNMENT`, `INPUT_INDUCED_TIMEOUT`; the opt-in `UNDECLARED_RESPONSE_FIELD`; and `UNRESPONSIVE_ENDPOINT`, which the `stateless` runner reports itself) |
| `FidelityLevel` | `EXACT` / `REDUCED` |
| `CredentialKind` | whether an identity's credentials are ones the target should accept: `VALID` / `INVALID` |

`Zone`, `Phase`, `SchemaType`, `Sensitivity` and the other vocabularies are
internal or kernel-owned and are not exported by the engine facade; import the
kernel's from `specforge_contracts`.

## Trace helpers

| Name | One line |
|---|---|
| `canonical_json(trace) -> str` | canonical JSON of a trace, for content-addressing |
| `split_userinfo(url) -> tuple[str, str \| None]` | split `user:pass@` out of a URL |
| `public_base_url(config) -> str` | the run's base URL with any `user:pass@` stripped, for anything shown to a user |
| `validate_replayable(trace, config) -> ReplayReadiness` | whether a trace can be replayed under this config |

## Logging, media types and spec seeds

| Name | One line |
|---|---|
| `ENGINE_LOGGER_NAME` | `"specforge_engine"`, the stdlib logger every engine record goes to — an isolated endpoint's traceback among them. The library adds no handler; the embedding process routes it |
| `is_json_media_type(media_type) -> bool` | whether a media type is JSON: its essence (lowercased, parameters dropped) is `application/json` or ends in `+json`. The compiler picks the body's wire with it, the transport its encoder, and the core's projection its preferred media type |
| `same_seed(left, right) -> bool` | whether two spec samples are one value: equal and of one type, so `1` is not `True`. How the dialect and the core deduplicate `default` and `examples` |

## Input validation (the policy boundary)

| Name | One line |
|---|---|
| `validate_endpoint_spec(spec, *, strategy)` | the ordered per-endpoint checks — types, allowed fields, ranges, phase split, focus fields, and the owner bundle — the first `PolicyError` wins ([ADR-015](adr/api.md#adr-015)). The range check covers numeric bounds and ISO `date` / `date-time` string bounds, which are parsed and compared chronologically so an inverted or incomparable date range is rejected. The owner-bundle check requires an `owner_only` endpoint's `owner_bundle` to be among the bundles it consumes, naming the consumed bundles otherwise. A `role_only` endpoint has no check here: a role cannot be judged against the compiled endpoint, so its coherence lives in the kernel and its holder check in the auth runner's precondition |
| `validate_property_field_references(semantic_property, *, known_fields, request_fields=())` | raises `PolicyError` when a `SemanticProperty`'s expression references a field outside `known_fields`, or a response rule reads one from the request (`source` `request`) outside `request_fields`; an input rule's request references are checked against `known_fields` |

## Domain exceptions

| Name | One line |
|---|---|
| `PolicyError` | boundary validation failed |
| `StrategyCompilationError` | a contract cannot become a strategy |
| `EngineError` | an execution invariant was violated |
| `AccessIdentityError` | the auth runner has no valid declared identity to run against; raised before the first request |
| `AccessUncrossableError` | an auth run crossed nothing while some endpoint was not public: its policy could not be crossed, or it declares none; `unprobed` maps each such endpoint to its `UnprobedReason`. Not raised for a run cut short. The core answers it `NOTHING_VERIFIED`. The runner and its modules are mapped in [Execution modes](execution-modes.md#auth) |
| `AllEndpointsHeldError` | the safety guard held back every endpoint of the run, so nothing would be sent; `held` maps each endpoint to its `HoldReason`. Raised before any request; the core answers it `NOTHING_VERIFIED` |
| `IdentityRejectedError` | the target refused an identity's credential, or its login, before the run's first request: `label`, `endpoint_id`, `status` (`None` without an answer) and `cause` (`IdentityRejectionCause`). The core answers it `IDENTITY_REJECTED` |
| `ConcurrencyLadderError` | a performance run's concurrency ladder cannot be honored — a step exceeds `max_concurrency`; raised before the first request |
| `RegistrationError` | a runner or a strategy profile was registered without what the engine publishes about it: a blank label or summary, or a variant selected by a field its options do not have; or an oracle registered with an alternative of `needs` that waits on more than one need no runner meets; `term` names it |

All descend from `SpecforgeEngineError`, never from `ValueError`
([ADR-001](adr/foundations.md#adr-001)). The full taxonomy, including
`EndpointCompilationError`, `StatefulLinkError` and the control signal
`StopExplorationError` (which carries a pass's `Cut` out of Hypothesis and is
never isolated as an engine failure), is importable from
`specforge_engine.exceptions`.

## Requests

These names are not on the facade. They are the vocabulary of how a request is
shaped and what it carries ([Requests](requests.md)), and the seams the runners'
own tests exercise.

| Name | Module | One line |
|---|---|---|
| `ZoneWire` | `models/wire.py` (also `specforge_engine.models`) | how a zone carries a value: `STRUCTURED` (a JSON body), `TEXT` (query, header, a form or multipart body), `SEGMENT` (path); `zone_wire(zone, media_type)` picks one |
| `TextAlphabet` | `models/wire.py` | the characters a compiled string draws from: `OPEN`, `PRINTABLE`, `WIRE_SENDABLE` |
| `RequestIntent` | `models/runtime/intent.py` (also `specforge_engine.models.runtime`) | frozen `(phase, poisoned, attack_family)`: what a request was drawn to test; `poisoned` is a `FieldAddress` or `None`, and a family needs a poisoned field |
| `ZoneDraw` | `models/runtime/draw.py` | what one zone's strategy draws: `values`, the `poisoned_field` (a `FieldPath`), if any, the `attack_family` of its value, if any, the `observed_fields` taken from the run's corpus, and the `varied_field` drawn outside valid values, the poisoned field by default |
| `BODY_ROOT` | `models/runtime/intent.py` | `"$"`, the field name of a body that is not an object |
| `FieldAddress` | `models/runtime/intent.py` | a frozen `(zone, field)` with a derived `path`: a name is one literal top-level key, `FieldAddress.at(zone, path)` a nested field spelled by its path; equality reads the zone and the spelling |
| `FieldPath` | `models/runtime/field_path.py` | a frozen tuple of segments, a key (`str`) or an index (`int`); the empty path is the body root; `spelled`, `parent`, `leaf`, `child`, `is_prefix_of` ([Field addressing](field-addressing.md#a-fields-path)) |
| `nested_path(spelled, values)` | `models/runtime/field_path.py` | the nested path a spelling names in recorded values, the whole key tried first; `None` for a whole key or no match |
| `PhaseBudget` | `models/runtime/stats.py` | a frozen `(planned, carried_in)`: one phase's planned examples at an endpoint, and those an earlier pass of the same identity left it; `+` adds two, `merge_phase_budgets` sums maps of them |
| `NO_BODY_DRAWN` | `models/runtime/draw.py` | the body zone's values when a draw sends no body; `None` is a drawn value, never sent |
| `CompiledBody` | `models/runtime/engine_input.py` | the compiled body: a `CompiledRequestPart` plus the `media_type` and the `file_fields` (properties declared `format: binary`, sent as file parts) |
| `CompiledRequestPart.poisoning_phases` | `models/runtime/engine_input.py` | the phases whose strategy poisons one of the zone's fields per draw; a subset of the compiled phases |
| `CompiledRequestPart.boundary_edges`, `FieldEdges` | `models/runtime/engine_input.py` | each field the `boundary` phase poisons from a finite list, as `FieldEdges(path, values)`, in zone order; what a `stateless` run sends once each ([Requests](requests.md#boundary-edges)) |
| `SentEvidence` | `models/runtime/results.py` | `(results, findings)`: what an endpoint had sent and found when its exploration stopped short; `requests_sent` counts the results that reached the wire |
| `kept_cut(current, cut)` | `models/runtime/run_status.py` | folds two cuts: one that halts the run outranks any recorded first, otherwise the first recorded stands |
| `BODY_ENCODERS` | `runtime/http/body_encoders.py` | the closed table of body encoders by media type essence: JSON, form-urlencoded, multipart. `encoder_for` resolves every JSON media type and every `text/*` one (a `TextEncoder` in its declared `charset`, UTF-8 by default) before reading it |
| `reserved_for(config_headers, identity)` | `runtime/http/reserved_headers.py` | the lowercased header names the credentials and the transport own |
| `guard_endpoint(endpoint_id, work, *, evidence)` | `runtime/bulkhead.py` | runs one endpoint's work, turning any exception but a control signal into an `EngineFailure` with an `engine_failure` cut |

## Strategy compiler

These names are not on the facade — they live under
`specforge_engine.strategy_compiler` and its `fields` subpackage. They are
the surface an extension registers against and the seams the compiler's own
tests exercise, documented for that reason
([Strategy compiler](strategy-compiler.md), [Extension guide](extension-guide.md)).

### `strategy_compiler`

| Name | One line |
|---|---|
| `compile(compiler_input) -> CompilationOutcome` | the whole compile; the facade re-exports it as `compile_strategies` |
| `build_generation_plan(endpoint, profile) -> GenerationPlan` | the per-endpoint example budget: the strategy's budget (the budget's `max_examples`, else the profile's `default_max_examples`) and its phase split, what a producer's contract adds on top (`extra_per_phase`), the cap on its items sent as given (`fixed_cap`), combination limits |
| `estimate_parameter_space(parameters) -> int` | the estimated combination count for a parameter map, capped at 10⁹ |
| `effective_phases(endpoint, base_phases) -> tuple[Phase, ...]` (`effective_phases.py`) | the profile's phases plus every phase extension the endpoint activates |
| `extension_draws(endpoint, base) -> dict[Phase, int]` (`effective_phases.py`) | what each activated extension's phase draws on top of `base`: its share of it, rounded up |
| `compile_zone(zone, params, ctx) -> CompiledRequestPart` | one zone's per-phase strategies plus its documentation schema (`zone.py`) |
| `build_zone_schema(params, *, force_required) -> dict` | the zone's parameters as a JSON Schema object |
| `ZoneCompileContext` | endpoint-wide knobs constant across an endpoint's zones: the `phases`, a `FieldKnobs`, and the body's media type; `wire_for(zone)` and `slot_for(phase, zone)` |
| `compile_body(spec, ctx) -> CompiledBody` | the body's per-phase strategies: its object fields as a zone, or its root as the field `$`; an optional body is left out of some valid draws (`body.py`) |
| `build_body_schema(spec) -> dict` | the body's documentation schema: its fields as an object, or its root as declared |
| `compile_parameter(name, contract, zone, slot)` | one parameter compiled for the slot's phase under its zone's alphabet and wire (`parameter.py`) |
| `poison_parameter(field, contract, zone, slot)` | the phase's `PoisonCandidate`s for the field at a `FieldPath` in the slot's phase, filtered to what its zone can send, or `None` when the phase has no candidate for it or focus keeps it out |
| `ParameterSlot`, `FieldKnobs` | the phase, wire and knobs a parameter compiles in; the endpoint-wide generation context, focus and sensitive fields |

### `strategy_compiler.fields`

| Name | One line |
|---|---|
| `compile_contract(contract, phase, *, context)` | resolve and build the strategy for a `(contract type, phase)` |
| `register_phase(phase)` | register a `GenerationPhase` under `(contract_type, name)` |
| `registered_phases()` | the keys currently in the phase table |
| `resolve_phase(contract, phase)` | the phase registered for a contract's type or its nearest ancestor |
| `isolated()` | a context manager giving the block its own phase registry, restored on exit |
| `GenerationPhase` | one `(name, contract_type, build, candidates, zone_variants, root_variant, edges)` mapping with three trait flags, `leaves_replace_whole`, `plain_fallback` and `spares_reserved_headers` ([Extension guide](extension-guide.md#a-phase-that-poisons-one-field)); `edges` lists the finite values `candidates` samples for a contract; a non-callable `build`, `candidates`, `edges` or variant source is rejected |
| `PoisonCandidate` | frozen `(value, attack_family, poisons)`: a value a field could be poisoned with, its family, if any, and whether it breaks the field's contract (`True` by default) or only varies it |
| `CandidateSource` | the Protocol of a phase's `candidates`: `(contract, *, context) -> SearchStrategy[PoisonCandidate] \| None` |
| `untagged(source)` | a value source adapted to a `CandidateSource` whose candidates carry no family |
| `ZoneVariantSource` | the Protocol of a whole-zone branch: `(ZoneVariantRequest) -> SearchStrategy[ZoneDraw] \| None`; the request carries `params`, `valid`, `always_sent`, `context`, `focus_fields`, `free_form` (the object holding the zone admits extra keys and declares no property of its own) and `inferred_fields` |
| `RootVariantSource` | the Protocol of a branch beside a body drawn whole: `(RootVariantRequest) -> SearchStrategy[ZoneDraw] \| None`; the request carries the `root` contract, `context` and `focus_fields` |
| `root_variants_for(phase, contract_types)` | the distinct root-variant sources the phase resolves for the types |
| `edges_for(phase, contract)` | the listed values the phase resolved for the contract poisons it with; `()` when it lists none |
| `candidates_for(phase, contract_type)` | the candidates of the phase resolved for a contract type, or `None` when it does not poison |
| `poisoning_phases(phases, contract_types)` | the phases that carry candidates for at least one of the types |
| `poisoning_strategy(contract, phase, *, context)` | the phase's candidates for the field, or `None` when the phase cannot poison it |
| `zone_variants_for(phase, zone, contract_types)` | the distinct zone-variant sources the phase resolves for the types on that zone |
| `GenerationContext` | endpoint-wide generation knobs a builder may read, the strategy's `attack_families` among them (`allows(family)`) |
| `EMPTY_CONTEXT` | the shared context for an endpoint with no attack knobs |
| `SchemaView` | typed, read-only view over a strategy contract (below) |

`SchemaView` properties, each returning a closed enum or a scalar, never a raw
key:

| Property | Returns |
|---|---|
| `value_type` | the `SchemaType` or `None` |
| `enum` | the enum tuple or `None` |
| `is_nullable` · `is_required` · `allow_extra_fields` | booleans |
| `minimum` · `maximum` · `exclusive_minimum` · `exclusive_maximum` · `multiple_of` | numeric bounds |
| `min_length` · `max_length` · `min_items` · `max_items` | length and size bounds |
| `numeric_minimum` · `numeric_maximum` · `string_minimum` · `string_maximum` | the bounds narrowed to a number or to a date string |
| `format` | the raw format string or `None` |
| `known_format` | the `SchemaFormat` for a recognized string format, else `None` |
| `numeric_format` | the `NumericFormat` (`int32`, `int64`, `float`, `double`) for a recognized numeric format, else `None` |
| `seeds` | the spec's `default` then its `examples`, each value once |
| `pattern` | the regex pattern or `None` |
| `property_count` | the object's declared property count |
| `json_schema` | the one raw `model_dump` — the zone schema and the jsonschema fallback |

### `strategy_compiler.fields.attack`

| Name | One line |
|---|---|
| `base_attack_candidates(contract, *, context)` | the attack candidates of a field no contract names profiles for: its type's default profiles, the default toggles |
| `build_base_attack(contract, *, context)` | the base candidates' values, or the valid strategy when none fits |
| `fitting_candidates(contract, candidates, *, context)` | the candidates, deduplicated first-seen, that fit the field's declared shape, or `None` |
| `tagged_base_payloads(value_type, request)` | the profile pools first, each spelling tagged with its profile, then the type's base payloads and toggle families |
| `sample_attack_payloads(payloads)` | the sampled-from strategy over deduplicated payloads, or `st.none()` when empty |
| `mass_assignment_variant(request)` | the body zone variant: the valid body plus one undeclared privileged key, at its top or inside one of its objects, from a `ZoneVariantRequest` |
| `mass_assignment_root_variant(request)` | the same for a body sent as an array, into the objects of its elements, from a `RootVariantRequest` |
| `AttackRequest` | everything a base-payload builder or toggle family needs for a field |
| `AttackToggles` | the eight payload-variant flags, pinned to the contract by a guard test; `AttackToggles.from_contract(contract)` reads an attack contract's, and `DEFAULT_ATTACK_TOGGLES` (`attack/request.py`) is the untuned set |
| `allowed_profiles(context, *sources)` · `allowed_candidates(candidates, context)` | the families, or the candidates, whose attack family the context allows |

### `strategy_compiler.fields.mutation`

| Name | One line |
|---|---|
| `build_mutation(contract, toggles, *, context)` | the mutation-phase strategy: a non-null valid seed with one operator the toggles enable applied, or the valid strategy when none applies |
| `build_base_mutation(contract, *, context)` | the mutation phase of a field no contract tunes, with `DEFAULT_ATTACK_TOGGLES` |
| `mutation_candidates(contract, toggles, *, context)` · `base_mutation_candidates(contract, *, context)` | one operator on a valid seed, as a `PoisonCandidate` whose `poisons` says whether the mutated value, as it travels, provably breaks the contract |
| `resolve_mutation_depth(context)` | the context's `mutation_depth`, or `DEFAULT_MUTATION_DEPTH` |
| `mutation_operators(value_type, toggles)` | the gate-enabled mutation operators for a schema type |
| `MutationOperator` | a frozen `(name, gate, apply)` mutation transform |
| `mutate_object(obj, depth)` | layered object mutation for prototype-pollution and overflow probing |

### `strategy_compiler.fields.security`

| Name | One line |
|---|---|
| `hacker_attack_candidates(contract, *, context)` | the attack candidates of the contract's declared families and toggles that the context allows and that fit the field's shape |
| `build_hacker_attack(contract, *, context)` | the sampled attack payloads of an attack contract, as bare values |
| `build_hacker_mutation(contract, *, context)` | `build_mutation` with the toggles the contract declares (`AttackToggles.from_contract`) |
| `hacker_mutation_candidates(contract, *, context)` | `mutation_candidates` with the toggles the contract declares |

### `shared`

Stage-neutral helpers, importable from `specforge_engine.shared`. Its
`phase_extensions` module is the registry of phase extensions — an extra generation phase that
activates, funds itself and refines its payloads only on the endpoints it applies
to ([Extension guide](extension-guide.md#add-a-phase-extension)).

| Name | One line |
|---|---|
| `PhaseExtension` | a frozen `(phase, applies, share, refiner)`; a non-callable `applies`/`refiner` raises `TypeError`, a `share` outside `(0, 1)` raises `ValueError` |
| `register_phase_extension(extension)` | register an extension under its own phase, replacing any previous one |
| `registered_phase_extensions()` | the extensions currently registered, in registration order |
| `phase_extension_for(phase)` | the extension registered for a phase, or `None` when it is not an extension phase |
| `isolated()` | a context manager giving the block its own extension registry, restored on exit (`shared.phase_extensions`; not re-exported by `shared`) |
| `is_field_addressed(zone, field, entries) -> bool` | whether an entry of an attack addressing list names the field (a `FieldPath`) or a field holding it, bare or by zone and dotted path |
| `leads_to_addressed_field(zone, field, entries) -> bool` | whether the field is addressed or holds a field an entry names |
| `addresses_declared_field(entry, zone, name, contract) -> bool` | whether an entry names the top-level field or a property or element its contract declares; the policy check of `focus_fields` |
| `value_at(values, path)` · `with_value_at(values, path, value)` | the value at a `FieldPath`, or `ABSENT`; a copy with it set, or removed for `ABSENT` |
| `first_provable_violation(value, contract)` | the first place a value, or `ABSENT`, provably breaks its contract, or `None`; what cannot be decided never violates ([Proving a violation](provable-violation.md)) |
| `DECIDABLE_FORMATS` | the formats whose checker's rejection proves a violation |
| `carried_value(drawn, contract, reading)` · `carried_violation(drawn, contract)` | a `DrawnField` as a server reads it under a `TextReading` (`STRICT`, `LENIENT`, `AS_SENT`), or `ABSENT`, or `UNREADABLE`; where it provably breaks its contract, read leniently |
| `is_omitted_field(value, wire)` | whether a field is left out of the request: a query, header or form field drawn `None` |
| `holder_admits_extra_keys(holder)` | whether an object admits undeclared keys |
| `holder_is_free_form(holder)` | whether an object admits undeclared keys and its spec declares no property of its own: the one object the mass-assignment generator and oracle leave alone |
| `validate_value(value, contract) -> bool` | whether a value fits a strategy contract's type, length, `enum` and range; read by the oracles and by the attack shape filter (`schema_check.py`) |
| `meets_declared_shape(value, contract) -> bool` | whether a value provably meets, at any depth, what `validate_value` leaves out: `pattern` (read as ECMA-262; an undecidable one is never met), `format` (with the 2020-12 checker; a format the checker cannot evaluate is never met; `password` and `binary` restrict nothing), `uniqueItems`, `minProperties`, `maxProperties`; read by the contract-completeness oracle (`schema_check.py`) |
| `is_sensitive_field_name(name) -> bool` | whether a field name holds a credential or a secret, by one normalized form; read by the redaction and the sensitive-data oracle (`sensitive_names.py`) |
| `is_stored_secret_name(name) -> bool` | whether a field name holds derived or private material a server keeps, a password hash or a private key; narrower than `is_sensitive_field_name`, read by the stored-secret rule ([Secrets in responses](secrets-in-responses.md#stored)) |
| `is_union(contract)`, `union_branches(contract)`, `declared_types(contract)`, `first_branch(contract, takes)`, `some_branch(contract, takes)` | a field contract's union of scalars: whether it is one, its branches, its own type or each branch's, and the first branch, or whether any, for which `takes` holds (`union_branches.py`; [Fields of several types](scalar-unions.md)) |
| `field_references(expression) -> tuple[FieldReference, ...]` | every field reference of a rule expression, once for each place it is named, in any node; also exported by the facade |
| `has_input_constraint(endpoint) -> bool` | whether the endpoint declares at least one input-constraint semantic property |
| `input_constraints(properties) -> tuple[SemanticProperty, ...]` | the properties classed as input constraints, in declaration order |
| `register_builtin_phase_extensions()` | the composition root (`phase_extension_builtins.py`, at the package root) that registers the built-in `semantic` extension; the package `__init__` calls it once |

## Suffix conventions

A type's suffix names the role it plays at the boundary
([ADR-003](adr/foundations.md#adr-003)):

- `*Contract` — input filled by the producer or the LLM.
- `*Options` — per-mode knobs passed to `run(options=...)`.
- `*Config` — global runtime (`ExecutionConfig`).
- `*Outcome`, `*Readiness` — a return with alternatives (a Result object).
- `*Result` — the aggregate output DTO (`EngineRunResult`).
- `*Report`, `*Stats`, `*Trace` — output components; persisted, never renamed.
