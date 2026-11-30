# Execution modes

`run(engine_input, config, mode, options=None, cancellation=..., observer=...)`
selects a runner object from a registry by `ExecutionMode` — never a branch, never
a boolean ([ADR-013](adr/api.md#adr-013)). Each runner satisfies the
`ExecutionRunner` Protocol (`mode`, `options_type`, `run`, `variants`,
`variant_for`). There are six built-in
runners, registered explicitly by `register_builtin_runners`. The optional
`cancellation` and `observer` signals — how a caller stops a run and watches it —
are covered on their own page ([Progress and cancellation](progress-and-cancellation.md)).

Stateless and performance share one loop template (`explore_endpoints`, a
higher-order function taking an `EndpointLoopSpec` value object that bundles the
steps that vary — `fuzz_one`, `evidence_of` (what an endpoint had sent when its
`fuzz_one` raised), `resolve` and `build_stats`
([ADR-043](adr/engine.md#adr-043))). Stateful (a supervisor that builds a fresh
state machine for every pass), replay (trace-driven), resilience (a fixed
chaos battery per endpoint) and auth (a per-endpoint provision-and-cross) each
have a genuinely different shape and write their own loop.

Before any runner starts, endpoints are ordered by risk (`order_by_risk`, on
`risk_score` then `Criticality` rank, most-risky-first and stable), so the most
critical endpoints are explored first and survive a deadline or target-down cut.
An endpoint with no risk metadata sorts as the neutral default, so a schema-only
run keeps its original order. The stateless runner then orders them by state flow,
producers before their consumers and deletes last, with risk breaking ties
([Run depth](run-depth.md#producers-first-deletes-last)).

Every mode logs in the identities that declare a login before its first request.
Every mode but `replay` then checks each valid identity's credential on a witness
request and watches it over the run ([Identities and sessions](sessions.md)).
When a valid identity sends a credential, the endpoints that end the session go
after the others: a final round in
`stateless` and `performance`, final passes in `stateful`, the end of the order in
`auth` and `resilience` ([Operations that end the session](session-endings.md)).

## Options per mode

| Mode | Options DTO | Fields |
|---|---|---|
| `STATELESS` | `StatelessOptions` | none — the mode exposes no tuning knob today |
| `STATEFUL` | `StatefulOptions` | `max_examples`, `step_count`, `max_distinct_bugs` |
| `REPLAY` | `ReplayOptions` | `trace`, `preserve_timing`, `capture` |
| `PERFORMANCE` | `PerformanceOptions` | `latency_sla_ms`, `load_factor`, `concurrency_ladder` |
| `RESILIENCE` | none | the built-in chaos battery |
| `AUTH` | none | the declared `identities` and each endpoint's `access` policy |

What each field means is in [Data flow](data-flow.md#per-mode-options).
`ExecutionConfig` and `Identity` are global runtime (base URL, credentials,
identities, concurrency), not per-mode options. `resolve_runner(mode)` and
`resolve_options(runner, options)` sit beside the registry: the first looks up
the runner for the mode (raising `EngineError` for an unknown one), the second
validates the caller's options against the runner's `options_type` and supplies
that mode's defaults when `None` is passed, so no runner repeats the check
([ADR-021](adr/engine.md#adr-021)).

## What each mode takes from a strategy

The strategy is compiled before any runner starts, and each runner declares, per
variant, which part of the compiled plan it sends
([Strategies and runner traits](strategies.md#runner-traits)):

| Mode · variant | Phases it sends | Honors a count | Opt-in oracles judge it |
|---|---|---|---|
| `STATELESS` | every phase the strategy plans | yes | yes |
| `STATEFUL` | `valid`, `transition` | yes, 100 unless asked for more | yes |
| `PERFORMANCE` flat | every phase the strategy plans | yes | yes |
| `PERFORMANCE` ladder | `valid` | no: `LADDER_STEP_SAMPLES` per step | yes |
| `RESILIENCE` | `valid`: the base request the chaos battery attacks | no | yes |
| `AUTH` | `valid` | no: one valid request, crossed between identities | yes |
| `REPLAY` | none: the recorded trace | no | no |

`runner_traits_for(mode, options)` returns the traits a run with those options
takes; the `performance` variant is `ladder` exactly when the options carry a
`concurrency_ladder`. Which invariants each variant can report, and which a
strategy, a producer or a latency SLA adds, is derived from the same traits
([What a run can find](reportable-invariants.md)).

## Cancelling a run

Every mode polls the run's `cancellation` token at its own natural boundaries —
between endpoints, generation passes, ladder steps, stateful passes, replayed
requests and shrink sends — and stops cooperatively: a unit already on the wire
finishes, the next never starts. The boundary-by-boundary table is on
[Progress and cancellation](progress-and-cancellation.md#where-the-engine-reads-it).

A cancelled run ends in the fourth terminal status, beside `completed`,
`truncated` and `aborted`: `RunStatus.CANCELLED`, carried by a `TruncationRecord` with reason
`cancelled`. It says the caller asked to stop and makes no claim about the API. A
cancellation outranks a soft budget or deadline cut but not a confirmed dead
target. The full behaviour, the events a run emits, and how a listener maps them to
the wire are on [Progress and cancellation](progress-and-cancellation.md).

## A failing endpoint is isolated

An exception the engine raises while exploring one endpoint never takes the run
down ([ADR-120](adr/engine.md#adr-120)). The endpoint is cut with the
`TruncationReason` `engine_failure`, its `detail` naming the error's type and
location (`<type> @ <file>:<line>`); what it had already sent and found is kept; the
traceback goes to the `specforge_engine` logger; and the run explores the other
endpoints and ends `truncated`. The control signals — a stop, a cancellation and a
safety-guard breach — pass through the bulkhead and still stop the run.

| Mode | Where the bulkhead sits |
|---|---|
| `STATELESS`, `PERFORMANCE` | around each endpoint's `fuzz_one` in the shared loop; in stateless, around each finding's shrink too, keyed by its endpoint, so a shrink that raises cuts that endpoint alone and the others are still confirmed ([ADR-133](adr/engine.md#adr-133)) |
| `STATEFUL` | around each pass: an exception the outcome table does not classify ends the machine as `MachineFailed`, cut at the endpoint whose rule raised, with every result kept |
| `RESILIENCE` | around each endpoint's battery; every result is recorded before it is judged |
| `AUTH` | around each endpoint's crossing; every result is recorded before it is judged |
| `REPLAY` | none: a replay re-sends a recorded trace and explores no endpoint |

The mechanism — `guard_endpoint`, `SentEvidence`, `kept_cut` — is on
[Engine internals](engine-internals.md#isolating-a-failing-endpoint).

## Stateless (default)

Fuzz each endpoint independently across generation phases; shrink each
confirmed failure to a minimal reproducer by its signature. A run with `DELETE`
endpoints and others does it in two rounds: the other endpoints are explored and
their findings confirmed first, then the `DELETE` endpoints, so a delete never
removes the resource a confirmation re-sends to. Only the second round announces
`confirming` ([ADR-214](adr/runners.md#adr-214)).

```mermaid
sequenceDiagram
    participant R as run
    participant SR as StatelessRunner
    participant Loop as runners.loop
    participant F as StatelessFuzzer
    participant Orch as AsyncOrchestrator
    participant Or as oracles.evaluate
    participant Fnd as findings

    R->>R: order_by_risk(endpoints)
    R->>SR: run(request, orchestrator)
    SR->>Loop: explore_endpoints(endpoints, EndpointLoopSpec(...))
    loop per endpoint
        Loop->>F: fuzz(endpoint, config)
        loop per pass, @given → batch
            F->>Orch: execute(batch) concurrently
            F->>Or: check → OracleVerdict
            F->>F: fold → RawFinding, or stop with a Cut
        end
    end
    Loop->>Fnd: resolve = shrink_groups → dedupe → build_stats (flaky counted by the shrinker)
    SR-->>R: EngineRunResult
```

A pass stops early with a `Cut` when the abort counters trip: too many
infrastructure failures (`MAX_INFRA_FAILURES`), or `MAX_CONSECUTIVE_SERVER_ERRORS`
consecutive 5xx on one endpoint, after which a liveness probe (one of
`SAFE_PROBE_METHODS`) decides between a defective endpoint and a target that is
down (`TruncationReason.TARGET_DOWN`). The streak counts the failures the oracles
judged: when every failure of a tripped streak is a finding (a dropped connection,
or a timeout the poisoned field induced) and the probe answers, the endpoint is
failing in a way the run reports, and the pass keeps exploring
([ADR-132](adr/engine.md#adr-132)). A streak of other timeouts at a live target is
settled by the endpoint's minimal valid request: answered, each timeout is an
`input_induced_timeout`; timed out three times, the endpoint is one
`unresponsive_endpoint` finding, cut `endpoint_unresponsive`, and the run goes on
([Endpoints that never answer](unresponsive-endpoints.md)).

The `valid` phase draws its path and query values partly from a **run corpus**:
the identifiers and produced values the run's own 2xx responses returned. A path
field takes one in 80 % of its draws, a query field in 20 %, and a request that
changes data takes only values the run itself created, unless the run allows side
effects, when it may also reuse values it only read; never a value a finding
pins. How the corpus is kept,
pinned and evicted is on [Run depth](run-depth.md#run-corpus).

A top-level request field whose schema is empty (`{}`: no type and nothing
constraining its value), in any zone, takes any value: any JSON value in a JSON
body, and a text, an integer, a number or a boolean where its zone carries text.
None of its values is taken as invalid, and the field no longer keeps its endpoint
out of the run.

### Revisits { #revisits }

Some requests only make sense once the run holds data: a comment whose `author_id`
names a user the run created, the detail of an order a listing returned. Once the
endpoints it explores first are explored and what they found is confirmed, a
`stateless` run sends some of them again, in two rounds, before its `DELETE`
endpoints and the operations that end the session:

| Round | Sends | Under |
| --- | --- | --- |
| Created references | An endpoint whose object body has a top-level field naming, before a last word `id`, a resource another operation creates (`author_id`, `authorId`): each such field set to a value the run created | The first live identity that created a value for every such field of the endpoint |
| Listed keys | A read (`GET`, `HEAD`) of one item of a collection, its path key set to a key the collection's listing returned | The caller that listed it |

Each round sends an endpoint up to `REVISIT_ROUND_EXAMPLES` (8) valid requests, no
more than its `valid` phase plans. Nothing is sent when no identity holds a created
value for every such field, nor to an endpoint whose exploration was cut. What a
revisit finds is reported as any other finding of the run, except that a finding
whose signature the run already settled adds to that finding's count and is not
settled again. A revisit sends no `endpoint_started` and announces nothing of its
own; the rounds are in `runtime/runners/rounds.py`,
`runtime/fuzzers/stateless/reference_round.py` and `listing_round.py`.

## Stateful

Drive sequences of linked operations as a dynamically built
`RuleBasedStateMachine`. On a new violation, Hypothesis shrinks the failing
step's **payload**; the engine then minimizes the **sequence** to the steps that
step needs, by re-sending recorded requests. Both shrinks are capped at
`STATEFUL_SHRINK_REQUEST_BUDGET` wire requests per finding.

```mermaid
sequenceDiagram
    participant SR as StatefulRunner
    participant Sup as supervisor
    participant MB as machine_builder
    participant HS as run_state_machine_as_test
    participant Rule as execute_rule_step
    participant Cls as run_pass
    participant Min as settle_outcome
    participant WR as RebindingResender

    SR->>Sup: fuzz_sequence(endpoints, config, StatefulOptions)
    loop supervisor loop
        Sup->>MB: build_state_machine(live, deps)
        MB-->>Sup: StatefulFlowMachine
        Sup->>Cls: run_pass(machine, settings)
        Cls->>HS: phases explicit, generate, shrink
        HS->>Rule: draw + guard_shrink_budget + send + check + probe
        Rule-->>HS: raise StatefulViolationError | ShrinkBudgetSpentError | step
        HS-->>Cls: violation | flaky | exhausted | budget cut
        Cls-->>Sup: MachineOutcome (honor_budget_cut applied)
        Sup->>Min: settle_outcome(outcome, resender, budget)
        Min->>WR: re-send the slice, rebound, then candidate deletions
        WR-->>Min: fresh results, or None if a send is blocked
        Min-->>Sup: PassOutcome (Reported with the verified, minimal sequence)
    end
    Sup-->>SR: StatefulExplorationOutcome
```

A stateful finding can end `refuted` or `unverified` as a stateless one does: its last
step is judged by the same [control requests](control-requests.md), after the minimal
sequence is re-sent. One step in ten (`VALID_STEPS_PER_AIMED_STEP`, 9 to 1) sends an
inferred-rule [witness](witnesses.md#stateful), or one of a field's declared `enum`
or `boolean` values, instead of a valid draw.

The machine runs Hypothesis's `explicit`, `generate` and `shrink` phases only.
Hypothesis's `explain` phase is left out: it re-runs the whole machine against the
target hundreds of times only to annotate Hypothesis's printed report, which the
engine never reads.

**How a consumer gets its values.** Captured values live in pools a rule draws
from, so what a pass may send never depends on the target's answers, and the
machine leads with a harmless read. A consumer drawn while a pool it reads is
empty sends its **producer chain** first, inside its step: the producers of what
it consumes, dependencies first, each link sent as a step of its own and as its
producer's simplest request as often as a drawn one. A read (a safe method that
invalidates nothing) whose chain gave nothing takes a value its own identity
produced in an earlier pass, and the steps that built that value are inserted
into its sequence ([ADR-205](adr/runners.md#adr-205)). A `DELETE` removes the
value it consumes from its pool, and a read that declares 404 or 410 is probed
after a delete of the same route.

**When the run stops.** A pass makes progress when the run gains a confirmed
defect, a flaky signature, a refuted or unverified finding, a widened
suppression, or loses a live endpoint to its breaker. A signature a control has
refuted or left unverified is suppressed whole for the rest of the run, unless
the run also confirmed it. The run stops after `STATEFUL_NO_PROGRESS_PASSES` (4)
passes in a row without progress, but never before it has sent its exploration
floor: `max_examples × STATEFUL_EXPLORATION_REQUESTS_PER_EXAMPLE (9) × live
endpoints` exploration requests, as long as its last pass sent one. It stops
early once the distinct defects, or the distinct flaky signatures, reach
`max_distinct_bugs` (default 25), and never runs more than `STATEFUL_MAX_PASSES`
(100) passes. When the passes stop with targeted endpoints never reached, further
passes run on them and on what produces their values, as long as each one finds
something ([ADR-206](adr/runners.md#adr-206)). The rules are on
[Stateful depth](stateful-depth.md#stateful-depth). A flaky pass outcome becomes a
flaky finding, counted in `findings_flaky` by occurrence and folded away when a
confirmed report already covers its signature ([ADR-047](adr/engine.md#adr-047)).
When a state link cannot be honored the run raises `StatefulLinkError` carrying
the partial exploration.

**A finding's sequence is settled and re-sent with fresh values.** A pass that
ends on a violation is settled before the supervisor reacts to it. The sequence
minimizer keeps the steps the violating step depends on through bundle values,
and every earlier step that changed one of those resources (an update, a payment,
a first delete), deletes every other step it can, and verifies each candidate by
re-sending it. Each re-sent step is rebuilt with the values the re-sent producers
returned this time, and a producer the target rejects without a value goes once
more with its strings rotated; a re-sent step is judged against the sequence it
was re-sent in ([ADR-207](adr/runners.md#adr-207)). The reported
`transition_sequence` is therefore one that reproduced on the wire, and a
confirmed finding keeps its steps, so `replay_finding` can replay it alone. When
the shrink budget cut a pass short, its best failure is re-sent once to verify it
before it is reported; one that does not reproduce is a flaky finding. The
mechanism is laid out in
[Engine internals](engine-internals.md#shrinking-and-minimizing-a-stateful-finding).

**A declared echo is checked on every later read.** Beside the probe right after
a trigger, an ordinary read of a resource whose producer declared echoed fields
is a `state_transition` finding marked `echo_overwritten` when it returns, in an
echoed field, what another resource of the same sequence was sent there, and no
write touched the resource in between ([ADR-208](adr/runners.md#adr-208)).

**Why an endpoint was never sent.** The exploration counts, per endpoint, how
often it drew the endpoint's rule and where its consumed values came from
(`consumer_values`: its own pool, a chain, or none and why). A targeted endpoint
the run never sent anything to gets an `unprobed_reason`: `rule_never_drawn` when
its rule was never drawn (also when its arguments could never be drawn), or the
`link_*` reason most of its draws met: `link_value_never_produced` (its producers
were sent first and returned nothing it could use), `link_producer_missing`,
`link_chain_cyclic`, `link_target_reserved`, `link_producer_cut_off` or
`link_value_other_identity`. A run cut short sets none, since its truncation
already explains the silence. Each makes the run's signal `degraded` with
`stateful_endpoints_unsent` instead of `endpoints_unreached`
([the values](../core/protocol/vocabularies.md#unprobed-reason)).

A dead target costs the run at most `MAX_INFRA_FAILURES` requests plus one
liveness probe: a run-wide watch feeds the shared `TargetLivenessMonitor` and, once
its probe confirms the target is down, blocks every send and cuts the run
`target_down`. One endpoint that stops answering while the rest of the target stays
alive is a different case, and stays the per-endpoint circuit breaker's job — it
takes that endpoint out of the machine so a live consumer is not starved of a
bundle. Both cases are laid out in
[Engine internals](engine-internals.md#stateful-sequencing).

## Replay

Re-send a recorded trace in order, at its recorded pace, until the target goes
down. `validate_replayable` reports readiness first; during the replay only
server errors are checked (no contracts are evaluated), and the verdict is a
`ReplayFidelity`.

```mermaid
sequenceDiagram
    participant RR as ReplayRunner
    participant VR as validate_replayable
    participant P as Pacer (Timed | Immediate)
    participant Rh as rehydrate_request
    participant Orch as AsyncOrchestrator
    participant LM as TargetLivenessMonitor
    participant Fi as assess_fidelity

    RR->>VR: validate_replayable(trace, config) → ReplayReadiness
    loop per TracedRequest, until the target is confirmed down
        RR->>P: wait_until(sent_at_ms)
        RR->>Rh: rehydrate_request(traced, config) → RequestBlueprint
        RR->>Orch: execute(blueprint)
        RR->>LM: observe(result) → stop reason?
    end
    RR->>Fi: assess_fidelity(trace, results, truncation) → ReplayFidelity
    RR-->>RR: EngineRunResult (findings=(), status, trace, fidelity)
```

`preserve_timing=True` selects the timed pacer, which waits until each
request's recorded `sent_at_ms`; `False` selects the immediate pacer.

`capture` (an `ExchangeCapture`, default `None`) asks for what each replayed
request sent and got back. Each one comes back on `EngineRunResult.exchanges` as a
`ReplayedExchange` (`sequence`, `endpoint_id`, `method`, `request`, `payload` by
zone, `sanitized_headers`, `media_type`, `status_code`, `response`,
`response_body`), redacted as a finding's evidence is: against the live
credentials it was sent with and the `sensitive_fields` the capture names. The
trace is unchanged; the exchanges are never part of it. The core asks for them in
a [finding's replay](../core/protocol/finding-replay.md#exchange).

### Consent to re-send { #consent-to-re-send }

The [safety guard](engine-internals.md#safety-guard) lets a replay through: it
re-sends what an earlier, guarded run sent. Two recordings carry requests the
guard did not hold, so the core re-sends them only with the caller's consent,
given again for this replay: one made with `allow_side_effects`, and one whose
original run ended `safety_breached`. Without `allow_side_effects` on the
`replay` call (`--allow-side-effects` on the CLI), the core refuses it with
`SIDE_EFFECTS_CONSENT_REQUIRED` before any request is sent, naming every one of
the two that applies, the breach first. Consent is per run, never inherited from the recording; on any
other recording the parameter is accepted and changes nothing, and it never
alters the recorded configuration the engine replays under.

### Sessions in a replay { #replay-sessions }

A replay logs in every identity that declares a login when it starts, and logs it
in again just before the first recorded request sent at or after each renewal the
recorded run made (`ExecutionTrace.session_renewals`), so the requests after a
recorded sign-out meet a live credential. It checks no credential, watches none
and retires no identity; a renewal the login refuses is logged and the replay
goes on ([Identities and sessions](sessions.md#replay)).

### Stopping on a dead target

A replay does not always end `completed`. A `TargetLivenessMonitor` watches the
stream of results as they come back. A streak of target failures
(`timeout`, `availability` or `connection_dropped`) reaching `MAX_INFRA_FAILURES`
(5) trips the liveness probe — up to `LIVENESS_PROBE_ATTEMPTS` (3) `HEAD`s to the
base URL, spaced by the backoff ([Target down](engine-internals.md#liveness-probe)):

- if the target is dead, the replay stops re-sending and ends `aborted` with the
  truncation reason `target_down`;
- if it answers, the run ends `truncated` with `infrastructure_abort` and stops
  as well — unless every failure of the streak was a judged failure: a dropped
  connection, or a timeout the request's poisoned field induced. Each replayed
  result is judged before the monitor sees it, so a live target that crashes or
  hangs on the recorded requests is showing what the replay is there to show,
  and it keeps re-sending ([ADR-132](adr/engine.md#adr-132)).

A request that was never sent is no evidence about the target — it neither
advances the streak nor clears it — and an isolated failure never cuts. When a
replay stops early, the trace it produced is a **prefix** of the recorded one, and
the truncation record travels in that trace. `assess_fidelity` compares only the
prefix, so the fidelity level (`exact` or `reduced`) describes that prefix alone.
Every recorded defect beyond the prefix was never re-sent, so the CLI rules it
`inconclusive` — absence of evidence, like a request that got no response. The
run status and the truncation reach the JSON report as for any other run.

## Performance

Fuzz under a scaled load with the latency-SLA oracle active. The
`GenerationPlan` is scaled with `.scaled(load_factor)`. A latency finding
(`latency_sla`, `latency_degradation`) and a crash (`not_a_server_error`,
`resilience_degradation`) are reported as observed, without shrinking: the
measurement, or the 5xx or dropped connection seen under load, is its own
evidence, and an unloaded re-send that does not reproduce it says nothing against
it. Every finding judged against the contract goes through the stateless shrink phase (`runtime/runners/shrink_phase.py`), its
re-send and its [control request](control-requests.md), so one that does not
reproduce ends `flaky` and one its control refutes ends `refuted`
([ADR-192](adr/findings.md#adr-192)).

A `latency_sla` finding shows, as its request, the payload sent most often among
its group's slow samples (on a tie, the one with the slowest sample, then the
first seen). Once the load is over, that request is sent alone
`LATENCY_CONTROL_SAMPLES` (3) times: its `control` holds their median as
`latency_ms` and each latency in `latency_samples_ms`, and the observation is
marked `slow_only_under_load` when every send came back clean and the median is
within `latency_sla_ms`. The finding stays confirmed either way
([ADR-210](adr/findings.md#adr-210)). Only the `flat` variant sends what a
producer's contract adds on top of the strategy's budget; each ladder step sends
the strategy's `valid` traffic alone.

```mermaid
sequenceDiagram
    participant PR as PerformanceRunner
    participant Loop as runners.loop
    participant F as StatelessFuzzer (latency_sla_ms)
    participant Or as LatencySlaOracle
    participant Fnd as findings

    PR->>PR: plan.scaled(load_factor)
    PR->>Loop: explore_endpoints(scaled, EndpointLoopSpec(resolve=...))
    Loop->>F: fuzz under load
    F->>Or: check → SLA breach
    Loop->>Fnd: latency and crash groups → materialize (no shrink)
    Loop->>Fnd: contract groups → shrink_or_leave_unverified (re-send, control)
    Loop->>Fnd: dedupe → build_stats
```

### The concurrency ladder

A `PerformanceOptions.concurrency_ladder` turns the mode from *"is every response
under the SLA?"* into *"does latency grow as the load grows?"*. It is a small
frozen value object — a strictly increasing tuple of `steps` and a `tolerance`
ratio (default `0.5`) — validated on construction: fewer than two steps, a
non-increasing progression, or a step below `1` is rejected before any run
starts.

A **step** is one concurrency level. For each endpoint the runner replays only
its `valid` phase, once per step, with exactly that step's number of requests in
flight — the step's concurrency temporarily caps the run's shared connection
pool, so a step of `8` sends eight at a time and no more. Every step sends the
same number of samples: `LADDER_STEP_SAMPLES` (120) times the run's `load_factor`,
rounded up to whole batches of `concurrency × identities` and split evenly across
the run's valid identities, so every identity's share is a whole number of
batches. 120 leaves six samples in the nearest-rank p95 tail. The size depends on
nothing in the endpoint's split, risk or contract budget
([ADR-145](adr/engine.md#adr-145)). Every step is
filled to that budget: when an endpoint's input space runs out before it (an
endpoint with no parameters has exactly one valid request), the step repeats
payloads until it is full. Repetition is the point here: a latency sample is as
good the second time. The flat load run, without a ladder, does not repeat. The
order the ladder walks is baseline-first.

The **first step is the baseline**: its p95 latency is the reference every later
step is judged against. A later step is **degraded** when its p95 exceeds the
latency its concurrency predicts, the baseline's p95 scaled by the ratio of
concurrencies, by more than the tolerance:

```
degraded  ⇔  p95 > p95_base × (concurrency / concurrency_base) × (1 + tolerance)
```

A server that queues requests grows its latency linearly with the requests in
flight; that is not a degradation, and the rule does not flag it. With the default
`0.5`, a step at concurrency 16 over a baseline at 1 degrades above 24 times the
baseline's p95. The baseline never degrades against itself. A step measured on no
samples, or judged against a baseline measured on none, is **unjudged**: its
`degraded` is `None`, never `False`, since nothing says it is healthy. When no step
of an endpoint's ladder is judged, the run's signal is `degraded` with
`load_unjudged`.

**A degradation is confirmed by measuring twice.** When the first round marks a
step degraded, the runner measures the baseline and every degraded step once more,
at the same size and concurrency. A step stays degraded only if it exceeds its
baseline in both rounds, each against its own baseline. The number of rounds is
`DEGRADATION_CONFIRMATIONS` (1), a constant. A step the confirmation did not
measure — the run was cancelled, or the first round was truncated — is not
degraded: an unconfirmed step is never reported. When nothing degrades in the
first round, nothing is measured again.

Each degraded step becomes one `LATENCY_DEGRADATION` finding. It is **anchored on
a real request**: the sent request whose latency sits at the nearest-rank p95 of
the step's confirmation window, so the finding points at an actual exchange rather
than a computed number. It counts under the `valid` phase in the endpoint's
`findings_by_phase`.
Its reproducer is the synthetic payload `{"concurrency_step": N}` naming the step.
Degraded steps that answered with the same response signature fold into one
report that names the rest through `represented_findings` — the profile already
records each step, so the report does not repeat them. The rule the finding cites
is intrinsic: *"a clean response's latency must not grow with concurrency beyond
the run's tolerance."*

If a step is **truncated** (a deadline or a dead target cuts it), the endpoint's
ladder ends there: the completed steps still form its profile, the unmeasured
ones are simply absent.

### The load profile

Whatever the ladder measures lands on the endpoint's stats as `load_profile`: a
tuple of `LoadStepStats`, one per completed step, each carrying the step's
`concurrency`, its full `LatencyStats` distribution, its `degraded` verdict
(`True`, `False`, or `None` when unjudged) and,
when the step was measured a second time, `remeasured`: the confirmation window's
`LatencyStats` (`None` otherwise).
This is where the per-step latencies live; the finding only points into it.

### Preconditions and the no-ladder guarantee

One condition is checked **before the first request** and fails typed with a
`ConcurrencyLadderError`: a step above the run's `max_concurrency` (it could never
run at that level). An endpoint whose split funds no `valid` examples still has a
baseline: the `valid` phase is compiled from the profile, and the step sizes its
own budget.

Leaving `concurrency_ladder` unset is the default, and the mode then behaves
exactly as it always has: the flat load run above, an empty `load_profile`, and no
degradation findings.

## Resilience

Send deliberately broken requests against each endpoint and watch for
degradation: a chaos request that returns a 5xx, or one the peer accepts and
then crashes mid-response, instead of degrading gracefully, is a
`RESILIENCE_DEGRADATION` finding.

```mermaid
sequenceDiagram
    participant RN as ResilienceRunner
    participant Orch as AsyncOrchestrator
    participant T as resolve_transport
    participant Or as oracles

    loop per endpoint
        RN->>RN: battery identity, or unprobed_reason
        RN->>RN: base payload (minimal valid draw), owner's resource bound
        RN->>Orch: execute the clean base request
        RN->>Or: evaluate_contract_free → 5xx or drop is a finding
        loop per registered chaos attack
            RN->>T: resolve_transport(attack.transport)
            RN->>Orch: httpx send_chaos, or raw dispatch_raw
            RN->>Or: check_response(chaos=attack.expectation) → degradation?
        end
        RN->>RN: base request failed → no attack is blamed
        RN->>Orch: resend each blamed 5xx's attacks → confirmed or flaky
    end
    RN->>RN: group → materialize (with control) → dedupe → build_unshrunk_stats
```

### The base request and its identity

Every attack targets one **base request** per endpoint. Its values are the
endpoint's minimal valid request, in every zone; a path parameter that draw
leaves out keeps a placeholder. For an `owner_only` endpoint the owner's resource
is provisioned first, through the provisioning package `auth` uses, and its values
are written into the request, so the battery attacks a resource its identity owns
([Run depth](run-depth.md#the-base-request)). It goes out under the identity the
endpoint's access demands, so a protected endpoint is attacked past its
authentication instead of answering `401` to the whole battery:

| The endpoint's access | The battery's identity |
|---|---|
| `role_only` | the first valid identity whose `role` is the required one |
| `role_only`, and no valid identity holds the role | none: the endpoint gets no request |
| `owner_only` | the first valid identity, which owns the provisioned resource |
| `owner_only`, and no valid identity declared | none: the endpoint gets no request |
| `authenticated`, or none | the first valid identity |
| no valid identity declared | anonymous |

A battery sent under an identity the endpoint refuses would measure the
authorization layer, not the endpoint's handling of a broken request. So a
`role_only` endpoint whose role no identity holds is left unprobed with
`unprobed_reason` `required_role_unheld`, an `owner_only` endpoint with no valid
identity with `owner_identity_missing`, and one whose resource could not be
provisioned with the provisioning's reason (`owner_producer_missing`,
`owner_chain_cyclic`, `owner_resource_unprovisioned`). Each makes the run's signal
`degraded` with `access_preconditions_unmet`.

Before the battery, the base request is sent **clean**, once, through the ordinary
send path, and judged like any request outside chaos. A 5xx or a dropped
connection there is a `not_a_server_error` finding on the base request, with the
base payload as its reproducer. The battery still runs and is recorded, but when
the clean request already failed no attack is blamed for a failure the endpoint
had without it. When the clean request succeeds, each attack's verdict stands
([ADR-108](adr/engine.md#adr-108)). The clean request is counted and traced like
the others.

The chaos battery is fixed data, registered from three groups that all fire on
every endpoint:

- **httpx-borne anomalies** — a slow, partial body; an oversized body; a deeply
  nested JSON body; and a body whose declared content type contradicts its
  bytes. These ride the httpx transport, which the run's one orchestrator client
  can express.
- **Framing-level anomalies** — malformed chunked encoding, a lied
  `Content-Length`, duplicate `Host` and `Content-Type` lines, an oversized
  header, a connection cut off mid-request, and a key duplicated in both the
  query string and the JSON body. httpx corrects these by design, so they travel
  over a raw socket instead (see below).
- **Repeated requests** — the same request sent several times in a row, probing
  for a rate limit or a duplicate-submission fault.

So an endpoint gets its clean base request, ten broken versions of it (the first
two groups) and `REPEATED_REQUEST_COUNT` (5) repeats: the counts the mode's
published summary states, computed from the battery itself
([Labels and summaries](strategies.md#labels-and-summaries)).

Each attack names the transport key that delivers it (`resolve_transport`) and a
builder that shapes it from the base blueprint; the runner never branches on the
attack. A `ChaosTransport` has two built-in implementations chosen by that key —
`httpx`, which routes through the orchestrator's client, and `raw`, which writes
the request byte for byte on a bare socket. Both share the orchestrator's one
concurrency slot, so the raw path takes a slot through `dispatch_raw` exactly as
the httpx path does through `send_chaos`.

The raw transport writes the headers httpx would have sent before the attack's
own: `Host` (from the base URL, never its userinfo), the Basic `Authorization`
httpx derives from a `user:pass@` in the base URL, and the base request's
headers (the run's configured headers and the identity's credentials). The
attack's lines come last and win, and the headers that frame the message or steer
the exchange (`Host`, `Content-Length`, `Transfer-Encoding`, `Expect`,
`Connection`, `Keep-Alive`, `Proxy-Connection`, `TE`, `Trailer`, `Upgrade`) are
the attack's alone. The duplicate-keys attack frames its JSON body with a
`Content-Length`, so the server reads it as a body.

The `ResilienceOracle` is the sole judge of a chaos response, because
`check_response` runs with `chaos=attack.expectation`, which the ordinary
server-error oracle stands down for. A 5xx is a degradation; a timeout or any 4xx
(429 included) degraded gracefully. A connection the peer accepted and dropped
is a degradation **unless the attack tolerates it**: each attack's
`ChaosExpectation` says whether a drop refuses it rather than crashing under it.

| Attack | A dropped connection is |
|---|---|
| `slow_partial_body`, `oversized_body`, `closed_mid_request` | a rejection: the server may cut off a request it will not finish reading |
| every other attack | a degradation |

On the raw socket, a reply whose first line is not an HTTP/1.x status line is a
drop: nothing at all, a status line cut short, or an answer without one. Only the
cut-request attack tolerates it, since a request cut inside its request line can
get back a bare error. A worker that writes a traceback to the socket and closes
is a crash under any other attack. The connection-cut-off attack half-closes the
socket and reads the server's actual reaction, so the verdict is the server's,
not an artefact of the client closing.

A half-close is a TCP operation that TLS cannot express. Over an `https://` base
URL the raw transport therefore decides **statically** — before it takes a
concurrency slot or opens a socket — that the mid-request-close attack is not
applicable, and returns an `unsendable_request` result with the detail *"raw socket
transport cannot half-close over TLS"* (the same
shape it uses for an unsupported scheme or a base URL whose host or port it
cannot parse). No finding is produced and the request is counted as
infrastructure in the endpoint's stats. Over `http://` the attack runs as usual.

### Confirming a server error

A 5xx blamed on an attack is confirmed before it is reported. After the battery is
recorded, and when the target is still answering, every distinct attack behind the
signature is resent twice (`RESILIENCE_RESENDS`) on a fresh base request. One
attack that gets the signature back on every resend confirms it, and the clean
base request sent afterwards becomes the finding's `control`; when every attack
misses it on some answered resend, the finding is `flaky`; a resend that gets no
answer leaves it confirmed. A resilience finding is never refuted. The full table
is on [Run depth](run-depth.md#confirming-a-server-error); the requests count in
`requests_shrink`, outside the trace.

### Stopping on a dead target

A resilience run does not walk every endpoint against a target that has stopped
answering. After judging one endpoint's battery, the runner feeds that batch to a
run-wide `TargetWatch` — the shared `TargetLivenessMonitor` composed for the run.
Once a streak of target failures reaches `MAX_INFRA_FAILURES` and the monitor's
`HEAD` probe confirms the target is down, the run stops before the next endpoint
and ends `aborted` with the truncation reason `target_down`, announcing one
`TargetDown` event with the verdict `LIVENESS_PROBE_FAILED`.

A probe that **answers** does not stop the run: the target is alive, a timeout on
one endpoint is not a finding, and the run continues to the next endpoint. Resilience has no per-endpoint circuit breakers, so the only
target-down verdict it reaches is `LIVENESS_PROBE_FAILED`.

The cut falls **between endpoints, deliberately**. The runner iterates endpoints
sequentially but dispatches each endpoint's battery concurrently, so a batch
already on the wire lands in full — walking every endpoint against a dead target
is what cost minutes, and stopping at the first confirmed-down endpoint boundary
is where the saving is. One boundary of what this detects: a target whose base URL
answers while every endpoint is broken is still walked in full, because any
answered result resets the streak.

## Auth

Cross the declared identities against each endpoint's access policy and watch
for a 2xx a caller should not have obtained — the BOLA/IDOR, broken-function-level
(BFLA) and broken-authentication classes. The runner reads the `access` section
the producer declared; an endpoint with no `access`, or a `public` one, is never
sent. A run that crosses nothing while some endpoint is not public, because no
policy is declared or none can be crossed, raises `AccessUncrossableError`, and
the core refuses it `NOTHING_VERIFIED` (below).

For every targeted endpoint the run crossed nothing against, the engine folds a
typed reason into `EndpointStats.unprobed_reason` (`UnprobedReason`):

| Value | The endpoint was left unprobed because |
|---|---|
| `declared_public` | its policy is `public`: nothing to cross, complete evidence |
| `access_undeclared` | it declares no access policy, so the run could not tell what to probe |
| `owner_producer_missing` | nothing in the run produces the owner's bundle or one its chain needs; a producer the safety guard held back counts as missing |
| `owner_chain_cyclic` | every candidate chain of producers for the owner's bundle comes back on itself |
| `owner_resource_unprovisioned` | every attempt to create the owner's resource failed, or its producer has no payload |
| `required_role_unheld` | no valid identity holds any of the `role_only` endpoint's `required_roles` |
| `required_attribute_unheld` | valid identities hold one of the roles, but none of them declares every attribute the policy also requires ([below](#required-attributes)) |
| `link_target_reserved` | a state link of the endpoint, or of every producer of the owner's resource, writes a bound value into a header a caller's credentials or the transport own ([Run depth](run-depth.md#a-link-into-a-reserved-header)) |

The first two are by-design skips; the other six are access preconditions the
run could not meet. Either way the endpoint is recorded and the run moves on to
the next one. `UnprobedReason` has more members. `owner_identity_missing` only
`resilience` reports: an auth run without a valid identity stops before any
request instead. `rule_never_drawn` and the other `link_*` reasons only a
`stateful` run reports ([stateful](#stateful)).

The run **fails fast before any request** on one condition only: no **valid**
identity is declared (`AccessIdentityError`); the core refuses such a run earlier
still, `REQUIREMENT_UNMET`, before producing its contracts. Everything else
degrades per endpoint. The run fails afterwards, with `AccessUncrossableError`
carrying the unprobed endpoints and their reasons, when it crossed nothing while
some endpoint was not public: its policy could not be crossed, or it declares
none. A run cut short by cancellation or a dead target does not raise it
([ADR-102](adr/engine.md#adr-102), [ADR-213](../core/adr/core.md#adr-213)). For
an `owner_only` endpoint the owner is always the first valid identity
(`config.valid_identities[0]`); a `role_only` endpoint privileges every valid
identity whose `role` is one of its `required_roles`, and that declares every one
of its `required_attributes` when it requires some, wherever it sits in the list.

An identity may declare the `tenant` (organization) it belongs to. When the owner
declares one, an `owner_only` endpoint is crossed **between tenants**: a valid
identity is a caller only when it declares another tenant, so a colleague of the
owner's tenant, who may legitimately share the resource, is never reported as an
intruder. An invalid identity and the anonymous request cross it whatever the
tenants. The core refuses an identities file that declares a tenant on some
identities sending valid credentials and not on others (`IDENTITIES_INVALID`): a
caller of unknown tenant could share the owner's, and its success would prove
nothing ([ADR-222](adr/runners.md#adr-222)). An identity may declare
`all_tenants = true` instead, a platform-wide account: it is never crossed against
an owner of a tenant, and an owner acting in every tenant is crossed only by
invalid credentials and the anonymous request. Without tenants, every other
identity crosses. On an `authenticated` endpoint that acts on a resource the run
creates, tenants add a probe: one tenant's identity creates the resource and an
identity of another tenant, with the same role, asks for it; a success is an
`access_control` finding under the rule `tenant_isolation`, `confirmed` only on a
read its controls and its re-send stand
([Tenant isolation](tenant-isolation.md)). `role_only` and `resilience` do not
read the tenant.

### A role that also requires attributes { #required-attributes }

An endpoint may need more than a role: an `admin` who is also `verified`, a
`staff` member holding the `billing` claim. A contract's `role_only` policy says so
in `required_attributes`, beside its roles:

```json
"access": {"policy": "role_only", "required_roles": ["staff"],
           "required_attributes": {"names": ["is_verified"], "grounds": {"basis": "stated", "quote": "..."}}}
```

An identity declares what it holds in the identities file, under `attributes`
([core REPL reference](../../user-guide/cli-reference.md#commands)). Every name, on
either side, is read trimmed and lower-cased, without one leading `is_` or `has_`,
so `is_verified`, `Is_Verified` and `verified` name one attribute.

| Who | What the run does |
| --- | --- |
| A valid identity holding one of the roles and every attribute | **Entitled.** The first one creates what the endpoint acts on, and `resilience` sends its battery under the first one not retired. It is never crossed. |
| A valid identity holding one of the roles without every attribute | Crossed. Its success is an `access_control` finding with `rule_id` `required_attribute`. |
| Any other identity, and the anonymous request | Crossed, as without attributes. Its success is the `role_only` finding it always was. |

A `required_attribute` finding names what was missing:

| Field | Value |
| --- | --- |
| `observation.marker` | `role_only` |
| `observation.expected` | `{policy, roles, role, attributes, missing_attributes}`: `role` only when the policy names one role, `attributes` every attribute required, `missing_attributes` those the caller lacks, each as the identities file reads it |
| `grounds` | The grounds the producer gave the attributes, never those of the roles |

> `alice` holds the role `staff` but got 200 from `POST /admin/flags` without the
> attribute `verified`, which the endpoint also requires.

**When no identity is entitled.** With no valid identity holding a role and every
attribute, the endpoint is unprobed: `required_attribute_unheld` when one holds a
role, `required_role_unheld` when none does. A required name that reads as nothing
entitles no one.

**Attributes a model only assumed are set aside.** When a model's contract requires
attributes it could not ground in the operation's own words (their `grounds` are
`assumed`, [Grounding a model's rules](../core/grounding.md#attributes)), and no
valid identity holding a role declares every one, the run does not leave the
endpoint unprobed: it crosses it by its roles alone, exactly as a policy without
attributes, and logs an engine warning naming the endpoint and the attributes. The
report does not carry that warning. An assumption is never a reason to verify less.

An identity declared with `credential = "invalid"` (see
[the core REPL reference](../../user-guide/cli-reference.md#commands)) carries a token
the target must reject — expired, revoked or garbage. Only the auth mode sends
requests under it, and only under the `authenticated` policy is it treated as a
distinct probe. Everywhere else — owner selection, role holders, the
stateless/performance budget split, stateful identity rotation — only the valid
identities take part, read from `config.valid_identities`. A run with only invalid
identities has no valid pool and stops with `AccessIdentityError`.

The package `runtime/runners/auth/` is split by the question each module answers:

| Module | Role |
|---|---|
| `runner.py` | `AuthRunner`: crosses the declared identities against each endpoint's declared access policy |
| `crossing.py` | `EndpointCrosser`: crosses one endpoint — plans it, binds its owner resources, sends its crossings and judges them |
| `judged.py` | judges one crossing's answer, and whether a re-send breaches again |
| `plan.py` | the vocabulary of one endpoint's access plan, and the request builders that produce it; no Hypothesis |
| `planners.py` | which planner an endpoint is tried with: the tenant probe's first where it applies, and why one was skipped |
| `policy_planners.py` | one planner per access policy: which bundles it needs, who creates them, and which identities it crosses |
| `crossed_callers.py` | who a planner crosses: the identities it does not entitle, across tenants when declared, and anonymous |
| `tenancy.py` | whether an `authenticated` endpoint is probed from another tenant, who creates its resource and who asks for it |
| `tenant_ruler.py` | sends the controls and re-sends that rule each caller of another tenant reaching a resource |
| `tenant_rulings.py` | how one such caller is ruled by its controls and its re-send |
| `tenant_settlement.py` | how their finding groups settle by ruling |
| `registries.py` | one resource registry per identity resources are created under: a resource belongs to whoever created it |
| `preconditions.py` | the precondition checked before anything is sent |

Owner-resource provisioning is shared with `resilience`, in
`runtime/runners/provisioning/`; neither runner imports the other:

| Module | Role |
|---|---|
| `owner_resources.py` | the run's owner resources: one per bundle, provisioned once and reused by every consumer |
| `payloads.py` | the Hypothesis draws of the valid payloads a plan crosses and provisions with, the minimal one first |
| `plan.py` | the shared inputs of a provisioning plan, its owner bundle, and how one request is built |
| `reserved_links.py` | whether a producer's state link would write into a reserved header |
| `producer_watch.py` | watches the provisioning's producer requests as the run watches its own |
| `constants.py` | `PROVISIONING_ATTEMPTS` and the other provisioning constants |

```mermaid
sequenceDiagram
    participant AR as AuthRunner
    participant Pre as preconditions
    participant Pl as planners
    participant Orch as AsyncOrchestrator
    participant Cap as state_link.capture
    participant Or as check_response (access_control)
    participant Fnd as findings

    AR->>Pre: require_identities · index_producers
    loop per endpoint (planner_for its access)
        alt owner_only
            AR->>Orch: provision the bundle chain, dependencies first (first identity)
            AR->>Cap: capture(response, production) → owner value | unprobed_reason
            AR->>Pl: write the value into the consuming zone/field
            AR->>Orch: re-send under every other identity (of another tenant, when declared), and anonymously
        else role_only
            AR->>Orch: provision what it acts on (first identity it entitles)
            AR->>Orch: send under every identity it does not entitle, and anonymously
        else authenticated
            AR->>Orch: one anonymous probe (config headers stripped), and one under each invalid credential
            opt tenants declared, resource the run creates
                AR->>Orch: provision it (creator), then send under each caller of another tenant
                AR->>Orch: control a read caller's success at the drawn id
                AR->>Orch: re-send a read refused there whose answer named the resource
            end
        end
        AR->>Or: check each crossing (access_expectation)
        Or-->>AR: 2xx for an excluded caller → violation
    end
    AR->>Fnd: access_control and crash groups → materialize (no shrink) → dedupe
    AR->>Fnd: contract groups → unverified → build_unshrunk_stats
```

Each endpoint is crossed with **one deterministic valid request** — the simplest
example of the VALID strategy, drawn once and reused. An endpoint whose valid
strategy draws nothing to cross with is cut `generation_exhausted`, with the detail
`<endpoint>: no valid request available to cross`: its own strategy produced no
candidate, so the run goes on to the next endpoint and ends `truncated`. What the
runner does with the request depends on the policy:

| Policy | What the runner sends |
|---|---|
| `authenticated` | one anonymous probe, with the config credential headers stripped so it is truly anonymous, plus one probe under **each** invalid identity's credential; the anonymous probe is skipped when one of those identities already sends no credential at all. With tenants declared, and a resource in the path the run can create, those probes go out for that resource, followed by each identity of another tenant sharing the creator's role (only the first on a write) ([Tenant isolation](tenant-isolation.md)) |
| `owner_only` | provision the owner's resource under the **first** valid identity, capture the bundle value from the response, write it into the endpoint's consuming zone/field, then re-send under every **other** identity and once anonymously, unless one of them already sends no credential at all. When the owner declares a `tenant`, a valid identity crosses only if it declares another tenant. Invalid identities cross as ordinary non-privileged callers |
| `role_only` | provision each resource the endpoint consumes that the run can produce under the **first** valid identity the policy entitles (holding any of the `required_roles`, and every required attribute), and write it into the request (a resource nothing produces keeps the simplest value its contract gives); then send under every valid identity it does not entitle (an identity with no role, and a holder of a role lacking an attribute, included) and once anonymously. Entitled identities are never sent; when every identity is entitled, only the anonymous request goes out. Invalid identities cross as ordinary role-less callers |

A crossing is a finding when the `access_control` oracle sees a success for a
caller the policy excludes: another identity or an anonymous request on an
`owner_only` resource, an identity holding none of the required roles, a holder of
one lacking a required attribute, or an anonymous request on a `role_only`
endpoint, or — on an `authenticated` endpoint —
an anonymous request, a request under an invalid credential, **or** an identity of
another tenant on a resource the run created in a tenant. A 2xx under an
invalid identity is reported under the same `authenticated` rule, naming that
identity; two invalid identities that both succeed produce two findings. The
finding names the caller (`identity_label`) and the policy it broke as the rule;
the credential is redacted like any other. With a single valid identity the
`owner_only` cross is owner-versus-anonymous only, and so it is when no identity
declares a tenant other than the owner's. Roles compare as exact strings — no
hierarchy, no case folding.

The `role_only` precondition exists because the comparison is exact: an identity
file that spells the role `Admin` against `required_roles` `["admin"]` declares no
holder, so without the check the runner would cross the real administrator and
report its legitimate 2xx as a bypass of a correctly guarded endpoint. Declaring
an identity with exactly the required role fixes the run
([ADR-053](adr/engine.md#adr-053)).

Provisioning is where an `owner_only` or `role_only` endpoint can be left
unprobed. A resource is provisioned **once per bundle per run** under the
identity that creates it (the owner, or the first holder of the role), each
creator with its own registry, and reused by every endpoint that consumes it; it is provisioned again only after a crossing that needed it
produced a finding. When the owner's producer itself consumes other bundles,
`plan_bundle_chain` orders the producers dependencies first and provisions each
link of the chain in turn; a chain that comes back on itself in every candidate
leaves the endpoint `owner_chain_cyclic`. Each bundle gets up to
`PROVISIONING_ATTEMPTS` (5) attempts with distinct payloads: the producer's
simplest valid request first, which carries the specification's examples, then
payloads drawn from a seed fresh for each run ([ADR-212](adr/runners.md#adr-212)). A status that captures nothing, or
a value no path segment can carry, moves on to the next payload; a qualifying
status whose declared field is null or missing means the producer broke its own
contract and ends the attempts. When no attempt yields a value the endpoint is
`owner_resource_unprovisioned`; the attempts are in the trace. Producer requests
feed the run-wide `TargetWatch` through `ProducerWatch`, like the crossings do, so
a dead target or a cancellation stops provisioning too.

Findings are **materialized without shrinking**: a cross-identity read is already
its own minimal reproducer. An `access_control` finding is confirmed, since its
control is the crossing itself, except one under `tenant_isolation`, which its own
controls and re-send confirm, leave `unverified` or refute ([Tenant isolation](tenant-isolation.md#controls)),
and so is a crash (`not_a_server_error`,
`resilience_degradation`), its observation being its evidence. A crossing runs the
whole oracle chain, so its response can also break an invariant judged against the
contract (a schema, a status code) that the crossing never controls; every such
finding is reported `unverified` and counted in `findings_unverified`
([ADR-192](adr/findings.md#adr-192)).

### Stopping on a dead target

Auth detects a dead target the same way resilience does. After crossing one
endpoint, the runner feeds that endpoint's crossings to a run-wide `TargetWatch`
composing the shared `TargetLivenessMonitor`; once a streak of target failures
reaches `MAX_INFRA_FAILURES` and the probe confirms the target is down, the run
stops before the next endpoint and ends `aborted` with `target_down`, announcing
one `TargetDown` event with the verdict `LIVENESS_PROBE_FAILED` (auth has no
per-endpoint circuit breakers, so no other verdict arises here). A probe that
**answers** does not stop the run — the target is alive and the run continues.

An endpoint whose policy sends nothing — a `public` endpoint, or one with no
`access` — leaves the streak untouched. As in resilience, the cut falls **between
endpoints**: each endpoint's crossings are dispatched concurrently, so a batch
already on the wire lands in full, and a target whose base URL answers while every
endpoint is broken is still walked in full.
