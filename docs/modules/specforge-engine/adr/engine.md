# Spec Forge Engine — Decision records — Engine

Part of the [Spec Forge Engine decision records](index.md). Decisions about
execution: the per-request record, how findings are counted, how runners are
composed, how a request is sent and checked, and what replay needs.

---

## ADR-017 — `ExecutionResult` is the canonical record of a request; stats and trace are projections { #adr-017 }

**Status:** accepted · `models/runtime/execution.py`, `runtime/findings/stats.py`, `runtime/trace/recorder.py`

### Context

A run produces one `ExecutionResult` per request. The counters in `RunStats`
and the `ExecutionTrace` are both built from that stream, but nothing said so,
and a reader could reasonably suspect that a counter and a trace row were
produced by different code observing different things.

### Decision

`ExecutionResult` is the canonical record of one request. The stats builders
and the trace recorder are projections of the stream of results — a read
model each — and never a second source of truth. This framing moves no code:
`stats` stays in `findings/`, the recorder in `trace/`.

### Rejected

Event-sourcing the run — an event log with the results and the findings
derived from it. There is no problem it would solve that the single stream of
`ExecutionResult`s does not already solve.

### Consequences

A counter has exactly one producer, and the trace and the stats of one run
always agree, because they read the same records.

---

## ADR-018 — Flaky findings are counted where they are observed, in the shrinker { #adr-018 }

**Status:** accepted · `runtime/findings/shrinker.py`, `models/runtime/results.py`

### Context

The shrinker already sees a flaky finding: a `ShrinkAttempt` with
`attempted=True` and no report is a search that ran and did not reproduce.
Deriving `findings_flaky` afterwards by subtracting confirmed from attempted
produces a number nobody measured, protected by a `ge=0` guard against going
negative — which is the guard admitting the subtraction can be wrong.

### Decision

The shrinker counts the flaky findings it observes into `ShrinkOutcome.flaky`;
the stats builder reads that field. No subtraction, no guard. The scope is the
stateless lifecycle, where the accounting partition — raw, confirmed, flaky,
collapsed, unverified — is the identity of the mode.

### Rejected

A five-mode finding ledger that tracks every finding's state across all
execution modes. The partition is a stateless concept: performance and
resilience materialize findings without shrinking, so labelling theirs
"confirmed" would report reproductions that never happened. The four stats
builders stay, one per lifecycle, sharing the per-endpoint back-fill.

### Consequences

`findings_flaky` is a measurement. The same counters as before for a stateless
run — the number was correct when the subtraction was right; now it is correct
by construction.

---

## ADR-019 — Stateful runs discard flaky findings { #adr-019 }

**Status:** accepted · Superseded by [ADR-047](#adr-047) · `runtime/fuzzers/stateful/outcome.py`

### Context

A stateful pass that fails and then does not reproduce under Hypothesis's
own re-check surfaces as a flaky failure without a nested `StatefulLinkError`.
It carries no minimal sequence and no report body; there is nothing to
materialize.

### Decision

`classify_pass_outcome` returns a `PassOutcome` for every way a pass can end;
the flaky outcome is discarded by the supervisor, deliberately, in one small
function whose docstring says so. `findings_flaky` is `0` for every stateful
run.

### Rejected

Counting the discarded pass into `findings_flaky`. It would report a defect
the run cannot describe, and the count would not be comparable with the
stateless one, which is measured per finding, not per pass.

### Consequences

The stateful stats builder sets `findings_flaky=0` explicitly. A reader of a
stateful run's stats should not take the zero as "nothing was flaky".

---

## ADR-020 — Finding resolution is a callable on the loop specification { #adr-020 }

**Status:** accepted · Superseded in part by [ADR-043](#adr-043) · `runtime/runners/loop.py`

### Context

Stateless, performance and resilience share the loop `explore → group →
resolve → dedupe → stats`, but resolve differently: stateless shrinks each
group to a minimal reproducer; performance and resilience materialize the
first member without shrinking. Two implementations, no third in sight.

### Decision

`EndpointLoopSpec` is a frozen value object bundling `fuzz_one`, `build_stats`,
`on_confirmed_down` and `resolve`, with
`Resolve = Callable[[Sequence[FindingGroup]], ShrinkOutcome]`. The loop runs
`resolve` after exploring every endpoint; each runner supplies its own.

### Rejected

A `FindingResolver` Protocol with one class per strategy — two
implementations do not justify a class hierarchy. A `BaseRunner` class with
the loop as a template method — inheritance where a function suffices, and a
base class every future runner would have to extend.

### Consequences

A runner that reuses the loop passes four callables in one object; a runner
whose shape is different (stateful, replay) writes its own loop and owes the
spec nothing.

---

## ADR-021 — Options are resolved beside the runner registry { #adr-021 }

**Status:** accepted · `runtime/runners/registry.py`

### Context

Each runner declares an `options_type`. Validating the caller's `options`
against it, and supplying the defaults when `None` is passed, is the same
three lines for every mode. Spread across the runners, they drift.

### Decision

`resolve_options(runner, options)` lives next to `register_runner` and
`resolve_runner`: resolve the runner by mode, then resolve its options, in
the one module that knows what a runner is.

### Rejected

Each runner validating its own options in `run`. It works until one forgets
the `None` case.

### Consequences

Adding a runner does not touch the dispatcher and does not repeat the options
handling; it declares `options_type` and the registry does the rest.

---

## ADR-022 — Replay readiness is a value object the engine computes { #adr-022 }

**Status:** accepted · Superseded in part by [ADR-045](#adr-045), [ADR-046](#adr-046) · `runtime/trace/`, `models/runtime/replay.py`

### Context

Replaying a trace needs the identities it was recorded under, credentials for
them, and a host that matches. Whether a trace can be replayed is a property
of the trace and the runtime config, judged by the same rules that rehydrate
a request — engine knowledge. A consumer that recomputes it by mirroring the
rehydration logic will drift from it.

### Decision

`validate_replayable(trace, config) -> ReplayReadiness`, exported by the
facade and living next to `rehydrate_request`. `ReplayReadiness` is a frozen
value with three tuples — `missing_identities`, `missing_credentials`,
`host_mismatches` — and `is_ready`, true only when all three are empty. It is
a Result object, not an exception: a trace that cannot be replayed is an
expected answer.

### Rejected

Leaving the check to the consumer. Also raising for an unreplayable trace:
the caller wants to show what is missing, not catch an error.

### Consequences

`EngineRunResult` carries no run status field; readiness is judged before the
run, fidelity after it, and the two are separate values.

---

## ADR-033 — A zoned payload is a value object with a body sentinel { #adr-033 }

**Status:** accepted · Superseded in part by [ADR-116](#adr-116) · `runtime/payload.py`

### Context

A generated request is a set of values keyed by request zone — path, query,
header, body. The body is unlike the other three: it can be absent, or it can
be drawn as JSON `null`. Modelled as a plain dict, an absent body and a body of
`None` collapse to the same thing, and a caller cannot tell "no body zone" from
"a body whose value is null".

### Decision

`ZonedPayload` is a frozen value object carrying the four zones plus the `Phase`
they were drawn for. The body defaults to a private `_NO_BODY` sentinel, so
`has_body` distinguishes an absent body from an explicit `None`. `with_field`
returns a copy with one field written; inputs are never mutated.

### Rejected

Threading a bare `dict[str, Any]` keyed by zone name. It cannot represent the
third body state, and a mutable dict passed down the injector invites a write
that the frozen contract is meant to forbid.

### Consequences

The three body states are distinct everywhere the payload travels; a payload is
copied, never edited in place; and the injector reads one typed shape instead of
guessing a dict's keys.

---

## ADR-034 — One stop signal crosses the `@given` boundary { #adr-034 }

**Status:** accepted · `runtime/fuzzers/stateless/state.py`, `runtime/fuzzers/stateless/exploration.py`

### Context

Stateless exploration runs inside a Hypothesis `@given`, whose callback must not
raise on a finding — a finding is data to accumulate, not a failure. But the
pass still has to stop early for genuine reasons: a deadline, an infrastructure
abort, a target confirmed down. Each reason needs to unwind cleanly out of
Hypothesis's own control flow and reach the code that records the truncation.

### Decision

There is one internal exception, `_StopExplorationError`, carrying a `Cut`
value (a `TruncationReason` plus optional detail). Whichever fold decides the
pass must stop sets the `Cut` on the shared state and raises that one
exception; the driver catches it once and turns the carried `Cut` into the run's
truncation record. Every abort reason travels the same channel.

### Rejected

A distinct exception type per abort reason, or a boolean the callback returns
that the driver re-checks. Multiple exception types multiply the catch sites,
and a return-value protocol cannot unwind Hypothesis's generation loop from
inside a batch fold.

### Consequences

The abort reasons stay data (`Cut`), the control flow stays one exception, and a
finding never rides the same channel as a stop — the callback appends, the cut
raises.

---

## ADR-035 — Exploration state is run-scoped; the liveness probe is shared across endpoints { #adr-035 }

**Status:** accepted · Refined by [ADR-223](#adr-223) · `runtime/fuzzers/stateless/state.py`, `runtime/fuzzers/stateless/folding.py`

### Context

Deciding whether a streak of failures means "this endpoint is broken" or "the
whole target is down" needs a request known to be safe to resend. Such a
request may have been seen while exploring an *earlier* endpoint; the endpoint
currently failing may itself expose no safe method. If the known-good request
resets with each endpoint, the adjudication has nothing to resend the moment it
is needed most.

### Decision

`ExplorationState` — results, findings, the abort counters — is fresh per
endpoint. The `LivenessProbe` is injected into it and **shared across every
endpoint of the run**, so the last safe-to-resend request persists between
endpoints. Adjudication resends it off-budget: if the target answers, the
failures are genuine findings; if not, the run cuts `TARGET_DOWN`.

### Rejected

A liveness probe scoped to each endpoint. An endpoint with only unsafe methods
could then never be adjudicated, and a target that died mid-run would be
mislabelled as that one endpoint's defect.

### Consequences

Per-endpoint bookkeeping stays isolated, while the one piece of knowledge that
is genuinely about the target — is it still alive — outlives any single
endpoint.

---

## ADR-036 — Oracles run as an ordered pipeline with central precedence, registered explicitly { #adr-036 }

**Status:** accepted · `runtime/oracles/precedence.py`, `runtime/oracles/registry.py`, `runtime/oracles/builtin.py`

### Context

Several independent checks judge one response — a 5xx, an undeclared status, a
wrong content type, a schema mismatch, an SLA breach, a chaos degradation. They
are not independent in *order*: an infrastructure failure must suppress the
rest, and a chaos response must be judged by the resilience rule before the
plain server-error rule sees it. The order is a property of the whole set, not
of any one oracle.

### Decision

Each oracle carries an `order: OraclePrecedence`, a named `IntEnum` value. The
registry runs them sorted by `(order, name)` as a Chain of Responsibility,
accumulating violations and stopping at the first terminal verdict. All
built-ins are registered explicitly in one function, never as a side effect of
importing a runner.

### Rejected

Magic integer priorities, or registration on import of each oracle module. Bare
integers hide the ranking's meaning and leave gaps to guess at; import-time
registration makes the active set depend on which modules were imported and in
what order.

### Consequences

Precedence is a readable enum, the built-in set is one function a test can start
empty from, and a new oracle slots into the order by declaring its precedence —
no dispatcher edit, no import-order surprise.

---

## ADR-037 — `FindingFacts` is the single subject of every crash report { #adr-037 }

**Status:** accepted · `runtime/findings/materializer.py`, `models/runtime/results.py`

### Context

A crash report is assembled from three different sources: a stateless finding, a
shrunk minimal payload, and a stateful transition step. Each has the same
essential subject — which endpoint, which method and phase, which violation,
the payload, the fields to redact — expressed differently. Three assemblers
would drift, and redaction could end up applied in one path and forgotten in
another.

### Decision

`FindingFacts` names that subject as one frozen value object, and
`build_crash_report(facts, blueprint, result, ...)` is the single assembler of a
`CrashReport`. Every source produces a `FindingFacts` and hands it to the one
builder, where redaction happens and nowhere else.

### Rejected

A `CrashReport` constructor per source. It repeats the ten-field assembly, and
the redaction step is exactly the kind of cross-cutting rule that goes missing
when it is not funnelled through one place.

### Consequences

A stateless report and a stateful one are the same object built the same way;
redaction is guaranteed because there is one door; and a new report source only
has to produce a `FindingFacts`.

---

## ADR-038 — The stateful machine is built in a builder, and a pass ends in a closed set of outcomes { #adr-038 }

**Status:** accepted · `runtime/fuzzers/stateful/machine_builder.py`, `runtime/fuzzers/stateful/outcome.py`

### Context

Hypothesis's `RuleBasedStateMachine` is a class with rules declared as
decorated methods at class-definition time. The engine does not know the rules
ahead of time — they are one per compiled endpoint, with bundles named by the
endpoints' state links. And a pass over such a machine can end many ways: a new
violation, a broken link, an exhausted generator, a flaky replay, a clean run —
each needing a different reaction from the supervisor, all funnelling through
Hypothesis's single raising surface.

### Decision

`build_state_machine(endpoints, deps)` assembles the machine subclass
dynamically — one bundle per referenced name, one rule per endpoint — so the
run-scoped collaborators live in a `RuleDeps` value object and never leak onto
the machine's `self`. `classify_pass_outcome` maps the pass's result to a
closed union `PassOutcome` (`Reported`, `LinkBroken`, `Exhausted`, `Flaky`,
`Completed`), and the supervisor `match`es on it. The one `try`/`except` is
isolated in that classifier.

### Rejected

A hand-written state machine, or letting the supervisor inspect raw Hypothesis
exceptions inline. Reimplementing sequencing and shrinking is a large surface to
own; scattering `except` clauses across the supervisor loses the exhaustiveness
a closed union gives a `match`.

### Consequences

The machine is data-driven from the endpoints, the collaborators stay off
`self`, and every way a pass can end is a named variant the supervisor handles
exhaustively.

---

## ADR-039 — A `StatefulLinkError` is reconstructed to name its endpoint, never mutated { #adr-039 }

**Status:** accepted · `runtime/fuzzers/stateful/rule.py`, `runtime/fuzzers/stateful/supervisor.py`

### Context

A state link can fail deep inside a rule — a production field is null, a dotted
path misses — where the code raising the error does not always know which
endpoint's rule is running. The endpoint identity has to be attached as the
error unwinds, and the error may resurface wrapped inside a Hypothesis
`FlakyFailure` after shrinking.

### Decision

`StatefulLinkError` is immutable in the sense that matters: when an endpoint
identity has to be added, a **new** error is raised from the original
(`raise ... from exc`), never a field assigned onto the caught instance. The
classifier reaches inside a `FlakyFailure` to recover a nested
`StatefulLinkError` and treats the pass as `LinkBroken`, carrying the partial
exploration out.

### Rejected

Mutating the caught exception to set its `endpoint_id`. A mutated exception
that is also re-raised elsewhere carries a value that depends on who caught it
last — the class of bug the frozen-by-construction rule exists to prevent.

### Consequences

An error's endpoint attribution is set once, at the point that knows it, by
construction; a flaky replay that hides a real link break is still surfaced as
one; and the partial exploration always rides out with the error.

---

## ADR-040 — Pacing is a strategy chosen by a factory, not a flag { #adr-040 }

**Status:** accepted · `runtime/replay/pacing.py`

### Context

A replay either reproduces the recorded send schedule or fires requests as fast
as it can. The runner should not branch on a boolean at each request to decide
whether to wait.

### Decision

`Pacer` is a Protocol with one method, `wait_until(sent_at_ms)`. `TimedPacer`
waits until each request's recorded offset, measured from a fixed `t0` so drift
never compounds and a past slot waits zero; `ImmediatePacer` never waits. A
factory, `pacer_for(options)`, picks one from `preserve_timing`. The runner
calls `wait_until` unconditionally.

### Rejected

An `if preserve_timing:` at each request. It puts the timing policy at the call
site, repeated per request, where the two behaviours cannot be tested in
isolation and a future third pacing mode would grow another branch.

### Consequences

The runner has one code path; the two pacing behaviours are separate, testable
objects with injectable clock and sleep; a new pacing policy is a new `Pacer`,
not a new branch.

---

## ADR-041 — A chaos transport is a Protocol resolved from a registry { #adr-041 }

**Status:** accepted · `runtime/runners/resilience/transport.py`, `runtime/runners/resilience/attacks.py`

### Context

The level-1 chaos battery expresses anomalies httpx can carry — an oversized
body, a slow partial body, a deeply nested body, a mismatched content type.
Later attacks will need framing-level control httpx cannot express, over a raw
socket. The runner should not learn a new delivery path each time such an attack
is added.

### Decision

`ChaosTransport` is a Protocol — `send(request: ChaosRequest) -> ExecutionResult`
— resolved from a registry by a string key. Every attack names its transport
key; `resolve_transport(key, orchestrator)` returns the live transport, raising
`EngineError` for an unknown key. Adding a transport is `register_transport(key,
factory)`; nothing that dispatches an attack branches on the attack itself.

### Rejected

A single transport with an `if attack.kind == ...` inside it. The runner would
then own every delivery mechanism, and a raw-socket transport would mean editing
the one that already exists rather than registering beside it.

### Consequences

A new delivery mechanism is a registration under a new key; the runner picks a
transport by the attack's declared key; and the level-1 attacks all map to the
one built-in `httpx` transport without the runner knowing how it works.

---

## ADR-043 — The shared endpoint loop is a higher-order function over a three-field spec { #adr-043 }

**Status:** accepted · Supersedes the loop-shape part of [ADR-020](#adr-020) · `runtime/runners/loop.py`

### Context

Two runners fuzz endpoints independently and differ only in how they resolve
findings: stateless shrinks each group to a minimal reproducer, performance
materializes the first member without shrinking. Everything around that — fuzz
each endpoint, group the findings, deduplicate, assemble the result and the
trace — is identical. A run also has to stop outright when the target is
confirmed down, not merely when one endpoint's budget runs out, and that verdict
has to outrank any softer cut already seen.

### Decision

`explore_endpoints(endpoints, spec)` is a higher-order function that runs the
whole loop — fuzz, group, resolve, dedupe, build the stats and the trace — and
`EndpointLoopSpec` bundles the three steps that vary: `fuzz_one`, `resolve` and
`build_stats`. Resolution runs once, **after** the loop, over the complete
`RunAggregate`, so a resolver sees every endpoint's results and truncation
before it decides. `is_target_down` reads a `TruncationReason.TARGET_DOWN` cut;
the loop stops the whole run on it and lets it outrank any cut already recorded,
while a softer cut keeps the first one seen. Only stateless and performance share
this loop; stateful, replay and resilience have a genuinely different shape and
each write their own.

### Rejected

Carrying a separate per-endpoint "target confirmed down" callback on the spec.
The target-down verdict is a property of the aggregate, judged where resolution
already runs, so a fourth callable duplicated a decision the resolver can make
from the `RunAggregate` it is handed.

### Consequences

A runner that reuses the loop supplies three callables in one frozen object; the
target-down cut ends the run and wins over any softer cut; and a runner whose
shape does not fit writes its own loop and owes the spec nothing.

---

## ADR-044 — The public findings are a closed union of outcomes; the counters stay measurements { #adr-044 }

**Status:** accepted · `models/runtime/findings.py`, `runtime/findings/assembler.py`, `models/runtime/results.py`

### Context

A run's `RunStats` already reports, per counter, how many findings were
confirmed, went flaky or were never verified. But the only findings a consumer
could actually inspect were the confirmed ones: `EngineRunResult` carried the
shrunk crash reports and nothing else. The flaky and the unverified outcomes
existed as numbers with no object behind them, so a caller could tell *how many*
findings did not reproduce but never *which signature* they belonged to.

### Decision

`EngineRunResult.findings` is a `tuple[Finding, ...]`, where `Finding` is a
discriminated union on `state` (`FindingState`): a `ConfirmedFinding` wraps its
`CrashReport`, while a `FlakyFinding` and an `UnverifiedFinding` each carry a
`FindingSignature` and the raw `occurrences` they stand for — one object per
signature, `occurrences` mirroring `CrashReport.represented_findings`. The six
`RunStats.findings_*` counters are unchanged and remain the measurement of
record; the union reifies them: the confirmed findings are the deduplicated
reproducers (`findings_unique`), the summed flaky occurrences are
`findings_flaky`, the summed unverified occurrences are `findings_unverified`.
`findings_collapsed` stays a counter only.

### Rejected

Replacing the counters with a length over the filtered union — a run's headline
numbers should be one cheap aggregate, not a re-count of a variable-length
structure. Leaving flaky and unverified as counters alone — a consumer that
wants to show what did not reproduce would have a number and nothing to point
at. Reifying `findings_collapsed` too — a collapsed finding is a duplicate a
confirmed reproducer already stands for, not a distinct symptom, so it has no
object of its own.

### Consequences

Every settled finding is a first-class object a reader can inspect; the counters
stay the measurement and the union reifies them, so the two can be reconciled;
and `collapsed` has no object precisely because it names duplicates, not defects.

---

## ADR-045 — Run status is derived by the engine from the truncation reason { #adr-045 }

**Status:** accepted · `models/runtime/run_status.py`, `models/runtime/results.py`

### Context

A run ends three ways: it ran to completion, a soft cut truncated it (a budget
or deadline reached), or an abort stopped it because continuing was pointless
(the target went down, a state link could not be honored). Which of the three a
run landed in depends on the truncation reason — engine knowledge — yet the
orchestrator that persists the run needs it as a plain value, and ADR-022 had
left `EngineRunResult` with no status field at all.

### Decision

`RunStatus` is a `StrEnum` (`completed` / `truncated` / `aborted`) and
`EngineRunResult.status` carries it. `run_status` maps the truncation reason:
no truncation is `completed`, `TARGET_DOWN` and `STATE_LINK_ABORT` are
`aborted`, every other reason is `truncated`. The engine derives it once, where
the reason is known; the orchestrator persists it as recorded.

### Rejected

Leaving the consumer to classify the `TruncationRecord`. It would mirror the
engine's own rule and drift from it — the same argument that made replay
readiness engine-owned in ADR-022. A run's terminal outcome and a replay's
pre-flight readiness are now distinct questions, each answered by its own value.

### Consequences

A run's terminal outcome is one enum on the result, produced where the
truncation reason is known. The persisted vocabulary reserves an extra `failed`
value for a run that raised before producing a result; the engine never emits
it, because a run that raises has no `EngineRunResult` to carry a status.

---

## ADR-046 — Replay readiness separates missing URL userinfo from a host mismatch, and checks every request's host { #adr-046 }

**Status:** accepted · `models/runtime/replay.py`, `runtime/trace/rehydrate.py`, `runtime/trace/replay_readiness.py`

### Context

A recorded trace strips the `user:pass@` userinfo out of every URL, and a
replay re-supplies it from the live config's `base_url`. Two different things
can go wrong: the `base_url` carries no userinfo to re-supply, or it points at a
different host than the trace recorded. ADR-022's readiness value folded both
into one `host_mismatches` tuple that was only consulted where userinfo was
needed, so a replay aimed at another host whose trace happened to keep its own
userinfo slipped past the pre-flight check and was refused only mid-rehydration,
as an exception rather than a readiness verdict.

### Decision

`ReplayReadiness` gains a fourth tuple. `missing_url_userinfo` lists recorded
hosts whose omitted userinfo the live `base_url` cannot supply; `host_mismatches`
lists recorded hosts that differ from the live host, checked for **every**
request regardless of userinfo. `is_ready` is true only when all four tuples are
empty, so a replay pointed at another host is refused before any request is
sent. The CLI's `replay` maps each tuple to its own error message.

### Rejected

Keeping the single host check gated behind the userinfo path. It left the
retargeting case to fail late, inside rehydration, as an `EngineError` the caller
could only catch — not as the readiness verdict a caller wants in order to show
what is wrong before it commits to a replay.

### Consequences

The two host-level failures a replay can hit are named separately and each maps
to its own message; and a trace can never be replayed against a host it was not
recorded for, because the host check is pre-flight and covers every request.

---

## ADR-047 — Stateful runs report flaky findings as an occurrence count { #adr-047 }

**Status:** accepted · Supersedes [ADR-019](#adr-019) · `runtime/fuzzers/stateful/flaky.py`, `runtime/findings/stats.py`, `runtime/findings/assembler.py`

### Context

ADR-019 discarded a stateful pass that failed and then did not reproduce, so
`findings_flaky` was always `0` for a stateful run. Once the reader surfaces
unconfirmed findings — flaky and unverified — that silence became a real gap: a
stateful step that misbehaved intermittently left no trace at all, while a
stateless one of the same shape was counted and shown. A flaky signal is
evidence worth reporting, even without a minimal sequence to reproduce.

### Decision

A flaky stateful pass becomes a `FlakyFinding`. The recovered violation is turned
into a `FindingSignature` (endpoint, phase, invariant, status, identity, body),
and identical signatures are accumulated with an occurrence count; a flaky event
that recovered no violation to sign is still tallied. `build_stateful_stats` sums
both into `findings_flaky`, and `reconcile_flaky_with_confirmed` folds away any
flaky finding whose signature a confirmed report already stands for, so a symptom
the run also confirmed is shown once, as a defect. `findings_unverified` stays
`0`: a stateful run confirms or minimizes every step as it goes.

### Rejected

Materializing a flaky pass into a full report. It carries no minimal sequence and
no reproducer, so it cannot be shown as a crash; the signature and its occurrence
count are all the run can honestly describe.

### Consequences

`findings_flaky` is a real measurement for a stateful run, and its flaky findings
reach the report document's `unconfirmed_findings` and the `inspect` views like
any other. A signature's `status_code` of `0` records a step that got no response
at all, a transport failure.

---

## ADR-048 — Semantic properties are checked by an always-on oracle, not an execution mode { #adr-048 }

**Status:** accepted · Superseded in part by [ADR-056](#adr-056), [ADR-104](#adr-104) · `runtime/oracles/semantic/`, `runtime/oracles/builtin.py`, `runtime/oracles/context.py`, `models/runtime/crash_report.py`

### Context

The producer can declare business rules for an endpoint — "the created article
keeps a non-empty slug", "the total is the subtotal minus the discount" — as a
`SemanticProperty`, a closed expression tree the kernel already carries all the
way to the compiled endpoint. Nothing judged them: they were validated for field
references and transported, then dropped. Checking them needs the response, so it
belongs in the oracle pipeline that already reads every response; the open
question was whether a new execution mode should own it, and how to evaluate an
LLM-authored expression without executing what the LLM wrote.

### Decision

The check is an ordinary registered oracle, `semantic_property`, at precedence
`SEMANTIC` (55) — between response schema (50) and latency (60). It follows the
family's dormant-until-its-datum shape: it registers unconditionally and returns
`CONTINUE` when the endpoint declares no rules, and it only speaks on a 2xx, since
a rule describes what a successful call promised. The expression is evaluated by a
`functools.singledispatch` over the kernel's six node kinds — never `eval` — so
nothing the LLM authored is executed. Evaluation is total: a missing field, a
type-invalid operation or an aggregation over a non-list yields an `UNDETERMINED`
sentinel, and boolean combinations use strong Kleene (K3) three-valued logic.
`UNDETERMINED` is a value the pipeline carries, **never** a finding — an
undecidable rule stays silent. A rule is a violation only when its root
expression evaluates to exactly `False`; a non-boolean root decides nothing. The
verdict is **non-terminal**, so a broken rule is recorded and later oracles still
run. A `RESPONSE_INVARIANT` is judged against the response body; an
`INPUT_CONSTRAINT` against the flattened request the server accepted — body keys,
query and headers in one namespace.

### Rejected

A dedicated execution mode for semantic checking. It would duplicate the request
loop every mode already runs and force the user to choose between fuzzing and
rule-checking, when the rules are just one more thing to observe about a response
the run already has. An interpreter over free-text or generated predicates was
also rejected: the closed six-node tree is enough to state the rules the producer
authors, and it can be evaluated without ever running foreign code.

### Consequences

A new `InvariantViolation.SEMANTIC_PROPERTY` member joins the vocabulary, and the
finding it raises carries only the invariant, not the rule's id or description —
the same shape every other oracle's finding has. Because the oracle is
non-terminal at precedence 55, a semantic violation and a latency violation can
both be recorded for one response. Path parameters are not reachable to an
`INPUT_CONSTRAINT`: the blueprint carries them only inside the request URL, so a
rule over a path parameter resolves to no value and stays undecided — a current
limitation of the input scope. (Superseded in part by [ADR-056](#adr-056): the
request now carries its typed path parameters, and a rule may name one.) The
oracle only observes: it never steers generation toward inputs that would break
an `input_constraint`, and it cannot
express a rule that relates a request field to a response field, because the
kernel has no namespace spanning both.

## ADR-049 — A finding names the rule it broke through a generic, stable channel { #adr-049 }

**Status:** accepted · Amends [ADR-048](#adr-048) · `models/runtime/crash_report.py`, `models/runtime/results.py`, `runtime/oracles/registry.py`, `runtime/oracles/semantic/oracle.py`, `models/runtime/findings.py`, `runtime/fuzzers/stateless/shrinking.py`

### Context

The semantic oracle ([ADR-048](#adr-048)) reports a business rule broken by a 2xx
as `InvariantViolation.SEMANTIC_PROPERTY`. That invariant is shared by every rule
an endpoint declares, so a finding raised under it was ambiguous the moment an
endpoint declared more than one rule: "the created article keeps a non-empty slug"
and "the total is the subtotal minus the discount" broke the *same* invariant, and
nothing downstream — the signature that decides whether two findings are the same
symptom, the crash report, storage, the report, the views — could tell them apart
or say which rule the API actually broke. A reader saw `semantic_property` and had
to guess. The rule that was violated is known at the oracle, exactly where the
verdict is decided; the question was how to carry it to the surface without
special-casing the semantic oracle into every layer it passes through.

### Decision

A `ViolatedRule` value object — a frozen `id` plus `description` — is the channel,
threaded through the pipeline every oracle already uses. An `OracleVerdict` gains
an optional `rule`; `evaluate` folds it into an `ObservedViolation` (invariant
paired with rule); a `RawFinding` carries the observed violations; the
`FindingSignature` gains a `rule_id`; the `CrashReport` gains a `rule` (with a
`rule_id` shortcut); and the id flows on into the `findings` table
(`rule_id`/`rule_description`), the report document and the views. The semantic
oracle is the first and only current emitter — every other oracle leaves the rule
`None`, and the channel is inert for them.

Two rules keep the channel honest. **Only the id is identity:** `rule_id` is part
of the finding signature, so two different rules broken on one endpoint are two
distinct findings, but the human-readable `description` is *carried, never
compared* — reworded prose never splits or merges a finding. **Reproduction is by
identity:** the shrinker's `_still_violates` accepts a minimized payload only when
it breaks the same invariant *and* the same rule id, so a minimal reproducer can
never end up named for a rule it does not actually break.

### Rejected

- **A semantic-only field on the crash report.** Bolting a `semantic_property_id`
  directly onto `CrashReport` would name the concept after one oracle and force
  every other layer to special-case it, when the shape ("the rule this response
  broke") is generic and belongs on the shared verdict → violation → signature →
  report path any oracle can populate later.
- **One `InvariantViolation` member per rule.** Minting an enum member per declared
  rule would make an open, per-API set masquerade as a closed vocabulary, break the
  invariant severity ordering, and make the signature depend on an enum that changes
  with every spec. The invariant stays the closed category (`semantic_property`);
  the rule id is the open detail carried beside it.
- **A free-text detail string.** A single human-readable sentence would read well
  but could not be compared, queried or ordered, and would tempt callers to parse
  identity back out of prose. Splitting id from description keeps a stable key for
  identity and free text for the human.

### Consequences

A confirmed semantic defect now names its rule end to end: the crash report and
`report.json`'s `defects` carry `rule_id` and `rule_description`, the HTML report
shows a **Business rule** row per defect and a **Rule** column in the unconfirmed
table, and the REPL labels the finding `business rule violated · <rule id>`. A
flaky or unverified finding carries only the `rule_id` — there is no reproducer,
so no description is stored for it. The report document's `schema_version` moves to
**1.5**. Every non-semantic oracle emits no rule for now; the channel is ready when
another oracle has a rule to name.

---

## ADR-050 — Access control is declared by the producer and checked by a dormant oracle woken by the auth runner { #adr-050 }

**Status:** accepted · Superseded in part by [ADR-102](#adr-102), [ADR-222](runners.md#adr-222) · Extends [ADR-049](#adr-049) · `specforge_contracts/access.py`, `models/runtime/access.py`, `runtime/oracles/access_control.py`, `runtime/oracles/precedence.py`, `runtime/runners/auth/`, `models/execution_mode.py`

### Context

Broken object-level authorization (BOLA/IDOR) and broken authentication are the
highest-impact API defects, and no amount of single-caller fuzzing finds them: to
know that a read *should* have been refused, the engine has to know **who owns the
resource** and send the same request as someone else. Two facts are missing from a
per-request view. The first is ownership — which identity a resource belongs to,
and against which endpoints that ownership is enforced. The second is a second
caller — the run has to establish a resource under one identity and then read it
under another. The engine already carries state-link bundles (a value produced by
one call and consumed by another) and a set of declared identities; the question
was where ownership is stated, and how the check avoids firing on the many
legitimate reads a run makes.

### Decision

Ownership is **declared by the producer**, as a fifth kernel section, `access`:
an `AccessPolicy` (`public` / `authenticated` / `owner_only`) and, for
`owner_only`, an `owner_bundle` naming the state-link bundle the endpoint consumes
whose producing identity is the owner. The policy boundary rejects an `owner_only`
endpoint whose `owner_bundle` it does not actually consume, so the link is
guaranteed before a run starts.

The check is an ordinary registered oracle, `access_control`, at precedence 25 —
between server error (20) and status code (30). It is **dormant**: it reads no
`endpoint.access` and returns `CONTINUE` unless a caller passes an
`AccessExpectation` through `check_response`, so an ordinary run never fires it.
Only the new `auth` runner supplies that expectation, and it does the work a
bypass check needs: it provisions the owner's resource itself under the first
declared identity, captures the bundle value, writes it into the consuming zone,
and re-sends under every other identity and anonymously. A 2xx for a caller the
policy excludes is the finding, carrying the caller's `identity_label` and the
policy as its `ViolatedRule` id through the generic rule channel ADR-049 already
built — the access oracle is its second emitter. The runner **fails fast** when it
cannot honor a link: a run without declared identities is an `EngineError`, and an
`owner_only` bundle with no producer in the run is an `AccessLinkError`, both
raised before the first request rather than running a meaningless pass.

The access oracle sits **before** the body-conformance oracles (content type,
schema) deliberately: it never reads the body, and those are terminal, so placing
it later would let a bypass that also returns a malformed body be masked by the
schema violation raised first. A bypass is the more severe fact and must win the
verdict.

### Rejected

- **Deriving ownership from transitions.** Inferring who owns what from the
  state-link graph would flag legitimate public reads — a resource a `POST`
  produced is not thereby private — and cannot express `authenticated`, which owns
  no bundle at all. Ownership is a producer statement, not a graph inference.
- **A `mode ==` branch in the stateless runner.** Cross-identity probing is a
  different shape (provision, then cross), not a knob on stateless fuzzing;
  bolting it on with a conditional would reintroduce the branch the runner registry
  exists to avoid ([ADR-013](api.md#adr-013)).
- **Judging on the endpoint's `access` section alone.** An always-on oracle that
  read `endpoint.access` would fire on every ordinary run's successful call, which
  says nothing about authorization because that caller *is* allowed. The finding is
  only meaningful against a crossing the runner set up, so the runner's expectation,
  not the section, is what wakes the oracle.
- **Skipping silently when the producer is missing.** An `owner_only` endpoint with
  no producer for its bundle cannot be crossed; treating that as "nothing to test"
  would report a green auth run that checked nothing. It aborts loudly instead.

### Consequences

The kernel moves to **0.3.0** and the engine pins `specforge-contracts>=0.3.0`.
There are now nine built-in oracles (the ninth at precedence 25) and six built-in
runners. `auth` runs take no options and materialize findings **without
shrinking** — a cross-identity read is already its own minimal reproducer. The
scope is deliberately narrow: with a single declared identity the cross is
owner-versus-anonymous only, and role escalation (admin, BFLA) is not yet
expressible — it waits until the `access` vocabulary grows a notion of role.

---

## ADR-052 — Raw-socket chaos transport for framing-level resilience attacks { #adr-052 }

**Status:** accepted · Extends [ADR-041](#adr-041) · Superseded in part by [ADR-105](#adr-105), [ADR-108](#adr-108) · `runtime/runners/resilience/raw_socket.py`, `runtime/runners/resilience/raw_message.py`, `runtime/runners/resilience/raw_attacks.py`, `runtime/http/orchestrator.py`, `models/runtime/execution.py`, `runtime/oracles/resilience.py`

### Context

The resilience battery began as anomalies httpx can put on the wire — an
oversized body, a slow partial body, a deeply nested body, a mismatched content
type. The most revealing attacks against an HTTP server, though, are malformed
at the protocol framing itself: a chunk that declares far more bytes than
follow, a `Content-Length` that lies, duplicate `Host` or `Content-Type` lines,
a header past any sane limit, a request cut off mid-flight. httpx is built to
make those impossible — it deduplicates headers, recomputes `Content-Length`,
validates chunking — so a well-behaved client can never emit them. The battery
needed a second delivery path that writes exactly the bytes it is given, without
correcting anything, while still respecting the run's single concurrency cap and
its timeout budget.

### Decision

A second `ChaosTransport`, keyed `raw`, delivers a `RawHttpRequest` — request
line, ordered header lines, body, and an optional truncation offset — byte for
byte over `asyncio.open_connection`, choosing TLS from the URL scheme. It is
selected by the same Strategy seam ADR-041 built: a framing attack names the
`raw` key and the runner resolves the transport for it, never branching on the
attack. The transport takes its slot through the orchestrator's new
`dispatch_raw` method, which occupies the same concurrency semaphore, stamps the
attempt and counts it on the wire as any httpx request would, but opens no httpx
client — so the raw path is one more attempt through the single concurrency
bottleneck, not a parallel one.

A connection the peer accepts and then drops before a complete response is a new
`ErrorCategory`, `connection_dropped`, held deliberately outside the
infrastructure categories so it reaches the resilience oracle and counts as a
degradation on the same footing as a 5xx — a crash mid-response is a crash. A
timeout or a 4xx (429 included) stays graceful. The connection-cut-off attack
half-closes its socket and reads whatever the server sends back, so the verdict
is the server's reaction, not an artefact of the client having closed. TLS cannot
half-close, so over an `https://` target the attack is not applicable and is
skipped as an `unsendable_request` rather than delivered a different way
([ADR-059](#adr-059)).

### Rejected

- **Forcing framing anomalies through httpx.** Every escape hatch (a custom
  transport, hand-built request bytes) still runs through httpx's framing
  normalization, so the anomalies simply never reach the wire. The point is to
  bypass the correction, which only a bare socket does.
- **A dedicated socket pool with its own concurrency control.** A second pool
  would let raw attacks run beyond the configured cap and skew the wire count and
  in-flight stamp. Sharing the orchestrator's one semaphore keeps a single,
  honest concurrency bottleneck for the whole run.
- **Treating a mid-response drop as an infrastructure failure.** Folding
  `connection_dropped` into `availability` would bury it in the stats and keep it
  from the oracle, so a server that crashes under a malformed frame would report
  as merely unreachable. A dropped connection after the peer accepted it is
  evidence about the endpoint, not the network.

### Consequences

The resilience battery is now three registered groups — httpx-borne anomalies,
raw-socket framing anomalies, and repeated-request sequences — all firing on
every endpoint, and adding an attack in any of them is still one data row against
an existing transport key. `ErrorCategory` gains `connection_dropped`, and the
resilience oracle degrades on it as well as on a 5xx. The raw transport speaks
only `http` and `https`; any other scheme yields an unsendable result before a
socket is opened. No new flag or mode appears — the mode is still
`--mode resilience`.

---

## ADR-053 — Role-restricted access is a fourth kernel policy, crossed against the roles the user's identities declare { #adr-053 }

**Status:** accepted · Superseded in part by [ADR-102](#adr-102), [ADR-212](runners.md#adr-212), [ADR-222](runners.md#adr-222) · Extends [ADR-050](#adr-050) · `specforge_contracts/access.py`, `models/runtime/execution.py`, `models/runtime/access.py`, `runtime/runners/auth/`, `runtime/oracles/access_control.py`, `exceptions.py`

### Context

ADR-050 made two access defects detectable: a caller reading a resource another
identity owns, and an anonymous request reaching an endpoint that requires
authentication. It left out the third high-impact class, broken function-level
authorization (BFLA): an administrative function that any authenticated user can
call, when only callers holding a role should. There is no owner resource to
establish here, so the owner-then-cross shape does not apply. Two facts are
missing instead. The first is which role the endpoint requires, and that is a
statement about the API, so it belongs in the contract. The second is which role
each caller holds. Only the user knows that, in the same way only the user knows
the credentials.

### Decision

The kernel's `AccessPolicy` gains a fourth member, `role_only`, and
`EndpointAccess` a second qualifier, `required_role`. Its coherence mirrors
`owner_bundle`: required exactly when the policy is `role_only`, rejected under
any other. A role is an exact, case-sensitive string with no hierarchy.

The caller's side is `Identity.role`, an optional non-empty string read from the
user's `--identities` file, never from a contract. An identity that declares no
role never satisfies a required role, so it is crossed like any other non-holder.

A `role_only` endpoint gets its own planner, registered in the auth runner's
per-policy table beside the other three. It provisions nothing: no state-link is
needed, because the function is not anyone's resource. It sends one
deterministic valid request under every declared identity whose role is not the
required one, plus one anonymous request. Holders are never sent. If every
identity holds the role, only the anonymous request goes out, which is still a
valid check. The table has a row for every `AccessPolicy` member and is indexed
directly, so a policy without a planner fails loudly rather than being skipped.

Before the first request, the runner checks that some declared identity holds
each `role_only` endpoint's required role. If none does, the run fails with
`AccessRoleError`, carrying `endpoint_id` and `required_role`, and its message
lists the roles the run did declare. The error is a sibling of `AccessLinkError`,
and the engine façade exports both, because both are configuration the user
fixes: add the producer, or declare the role.

The `access_control` oracle judges `role_only` without conditions. It never sees
roles, which live on the run's config, and the planner only crosses callers who
lack the role, so any 2xx on that expectation is a violation. The rule id is
`role_only`. The description names the caller, or an anonymous request, and the
required role, but never the caller's own role; the `identity_label` already
points back into the user's file.

Validation happens in two layers, not three. The kernel enforces coherence and
the runner precondition enforces that a holder exists. `policy/` gets no
`role_only` rule, because the compiled endpoint has no role vocabulary to check a
role against.

### Rejected

- **Running without a holder.** Unlike a missing producer, a missing holder
  does not make the crossing impossible to build; it makes the crossing wrong.
  Roles compare exactly, so an identities file that spells the role `Admin`
  against a `required_role` of `admin` would put the real administrator among
  the crossed callers. Its legitimate 2xx would then be reported as a bypass of
  an endpoint that is correctly guarded. A typed error is fixed with one line,
  but a false finding, once reported, cannot be taken back. Relaxing the check
  later only means removing it.
- **Treating an identity without a role as a wildcard.** An incomplete identities
  file would then quietly produce zero findings, and a green run would have
  checked nothing.
- **A `role_only` rule in `policy/`.** The compiled `EndpointSpec` has no role
  vocabulary, and roles exist only in runtime configuration, so there is nothing
  to check the required role against at compile time.
- **Provisioning a resource first.** A role-restricted function has no owner.
  Copying the `owner_only` shape without its reason would add a request that
  proves nothing.
- **Widening `AccessLinkError` with an optional role.** The result is a bag of
  optional attributes whose invariants nobody enforces, under a name that no
  longer describes the failure. A missing role is not a broken state-link, so it
  gets its own exception.
- **One access model per policy (a discriminated union).** This would make an
  illegal qualifier unrepresentable without a validator. But the wire JSON stays
  identical while every consumer's Python surface changes. The option comes back
  the day one policy needs two qualifiers.
- **Putting the caller's role, or the set of holders, in the expectation.** Either
  gives the oracle more to say, but it breaks the one-qualifier-per-policy shape
  that both coherence checks share. The decision about who is entitled already
  lives in the planner, the one component that sees the roles.

### Consequences

The kernel moves to **0.4.0** and the engine now requires it (`specforge-contracts>=0.4.0`), since it reads `role_only` and `required_role`; the change to the contract wire is additive. The auth runner now has one
planner per policy, and its package is split by question: `plan.py` holds what a
plan is and the request builders, `planners.py` who builds it for each policy,
`preconditions.py` what must hold before the first request, and `runner.py` the
only module that sends. A `role_only` endpoint costs one request per non-holder
plus one anonymous request. Two identities without the role that both succeed
produce two findings, since `identity_label` is part of the finding signature.

The scope stays narrow on purpose. Each identity holds one role, compared by
equality. Role hierarchies are not modelled, because a hierarchy is specific to
each API and cannot be inferred. A caller with several roles is declared as
several identities, and cross-tenant isolation is still not expressible.

## ADR-054 — The semantic phase steers generation toward a declared input constraint { #adr-054 }

**Status:** accepted · Supersedes the "never steers generation" clause of [ADR-048](#adr-048) · Superseded in part by [ADR-056](#adr-056) · Refined by [ADR-200](measurement.md#adr-200) · `models/phase.py`, `strategy_compiler/conditional_phases.py`, `strategy_compiler/fields/builtin.py`, `budget/reservation.py`, `runtime/fuzzers/phases.py`, `runtime/fuzzers/semantic/`, `runtime/oracles/semantic/scope.py`, `runtime/oracles/semantic/declared.py`

### Context

The semantic oracle ([ADR-048](#adr-048)) reports a 2xx that breaks a
producer-declared `input_constraint` — a rule such as `end > start` or
`quantity <= limit`. But it only judges the requests generation happens to
produce, and in-spec generation breaks such a rule only as often as the schema
does: measurably about as often as chance for a wide, low-density body, and never
for a rule that excludes a single value from a million-wide range. A defect the
oracle can recognize but generation never provokes is not tested. The rule is
known at compile time, on the endpoint; the question was where to make generation
aim at it without disturbing the endpoints that carry no such rule and without
ever sending a schema-invalid request to fake a violation.

### Decision

A new generation phase, `semantic`, that directs generation at the constraint,
mixed with valid draws that hold it and an unfiltered valid draw that guarantees
candidates.

It is **conditional**, not a static split row. `CONDITIONAL_PHASES` maps
`Phase.SEMANTIC` to a predicate — the endpoint declares at least one
`input_constraint` — and a share, `SEMANTIC_SHARE` = 0.10. `effective_phases`
compiles the phase only for an applicable endpoint, and `effective_split` reserves
its 10% out of whatever split was already resolved (`reserve_share` normalizes the
rest and rescales it by `(1 - share)`), so it works for a profile split, a custom `phase_split`, or
the aggressiveness-derived `security` split alike. The 10% is the phase's weight, not
its whole budget: an endpoint with `k` input constraints gets at least `k` semantic
examples, as far as its budget reaches ([ADR-200](measurement.md#adr-200)). An endpoint with no such rule is
compiled exactly as before. At the field level the phase is a valid strategy; the
whole-payload direction lives in the engine, applied once per endpoint through
`refine_for_phase`, because a cross-field relation is a property of the assembled
request, not of any one field.

`build_semantic_payloads` builds, per constraint, a violating arm and a conforming
arm, plus one unfiltered valid arm. A field against a numeric literal, and two
fields sharing a schema, are **constructed** directly — bounds rewritten from the
comparison and intersected with the declared bounds, or the drawn values
rearranged — so the directed draw is cheap and never leaves the field's declared
schema. Every other shape **filters** valid draws by the rule. The valid arm means
a rule no arm can decide never empties the phase, so the run never truncates on it;
such a rule simply degrades to valid draws, the same silence the oracle already
keeps on an undecidable rule.

Generation and evaluation share one scope. `flatten_input_scope` and
`resolve_declared_field` are the single functions both the oracle and the phase
read, so the two cannot disagree on what a rule sees or where a field lives; a value
that contradicts its declared type is dropped from that scope, so a 2xx to a
wrong-typed input is not reported as a business-rule violation: the rule does not
speak about that input. The oracle's verdict is otherwise unchanged. (Superseded in
part by [ADR-056](#adr-056), which adds the path zone to this scope at the lowest
precedence.)

### Rejected

- **A dedicated execution mode.** Same reason ADR-048 gave for the check itself:
  it would duplicate the request loop and force the user to choose between fuzzing
  and rule-directed generation, when directed draws are just one more phase of the
  run the endpoint already has.
- **Filter-only generation.** Keeping only the filter arms is the simplest design
  and was measured: on a wide, low-density body it sends violating requests barely
  above chance, so the phase would not meet its own purpose. A known problem gets
  the mechanism that solves it, not a documented limitation.
- **Bounded rejection sampling.** Drawing the valid body many times per example to
  fish out a violation trips Hypothesis's health checks on wide bodies and can
  exhaust the phase, tipping a clean run to `TRUNCATED`. Constructing the field is
  both safe and directed at a cost independent of body width.
- **A per-endpoint static split row for every endpoint.** Adding `semantic` to
  every profile's split is simpler in the compiler but spends budget on endpoints
  that declare no rule and pads every endpoint's report with a phase that tested
  nothing — a report implying rules were checked where none exist. The conditional
  phase confines both the cost and the claim to the endpoints that carry a rule.

### Consequences

The `Phase` vocabulary gains `semantic`, and `FindingRecord.phase` lists it.
A finding's signature carries its phase, but reports are deduplicated after
shrinking with the phase left out, so a violation the plain valid phase also
reaches is reported under whichever phase found it first. An endpoint that declares no input constraint is
untouched: no phase, no split change, byte-identical output. This supersedes
ADR-048's consequence that the oracle "never steers generation" — the observation
still lives in the oracle, but a conditional phase now aims generation at the same
rule. Directedness is bounded by what an honest generator can build: where the
declared schemas already imply the constraint, no arm can produce a violation
without sending a schema-invalid request, so the phase produces none and stays with
valid draws.

---

## ADR-055 — A phase extension is one registered value object, and every finding names its rule { #adr-055 }

**Status:** accepted · Extends [ADR-054](#adr-054), completes [ADR-049](#adr-049) · Extended by [ADR-200](measurement.md#adr-200) · `phase_extensions.py`, `phase_extension_builtins.py`, `__init__.py`, `strategy_compiler/effective_phases.py`, `runtime/fuzzers/phases.py`, `runtime/oracles/verdict.py`, `runtime/oracles/rules.py`, `models/runtime/crash_report.py`, `runtime/oracles/builtin.py`, `runtime/oracles/latency.py`, `runtime/oracles/resilience.py`, `runtime/fuzzers/stateful/transitions.py`

### Context

Two facts about the engine's edges had drifted apart from the shape they deserved.

The **semantic phase** ([ADR-054](#adr-054)) is one concept — a phase that turns on
for the endpoints that carry an input constraint, reserves a slice of their budget,
and refines their payloads — but it was declared in private places that never
import each other: a table in the compiler holding its predicate
and share, and a separate refiner table in the engine holding its whole-payload
rewrite. Adding a second such phase, or reading how the semantic one is wired, meant
finding and keeping two tables in two layers consistent by hand, with nothing forcing
them to agree. (The prior shape is described in [ADR-054](#adr-054); this record
replaces it.)

The **rule channel** ([ADR-049](#adr-049)) let a finding name the rule it broke, but
only the semantic and access-control oracles ever named one; every other invariant
left the rule `None`. A reader who opened a 5xx, an undeclared-status or a latency
defect saw an invariant value and no statement of the requirement it broke, and every
renderer showed whatever rule arrived as a business rule, because only contract-declared
rules had ever arrived.

### Decision

**A phase extension is one value object in one registry.** `PhaseExtension` is a
frozen `(phase, applies, share, refiner)`: the phase it adds, the predicate over the
`EndpointSpec` that activates it, the fraction of the budget it reserves, and the
payload refiner it applies. A package-root registry holds them, and both readers —
the compiler's `effective_phases` / `effective_split` and the engine's
`refine_for_phase` — read the same registry, so the endpoints that compile the phase
are exactly the ones that fund it and the one that refines it. Because a phase
extension spans two layers, it is registered from a **composition root**
(`phase_extension_builtins.py`) that the package `__init__` calls once; the built-in
`semantic` extension is its only current entry. A `PhaseExtension` validates itself
at construction — a non-callable `applies` or `refiner` raises `TypeError`, a `share`
outside `(0, 1)` raises `ValueError` — so a half-declared extension fails loudly
rather than skewing a budget silently.

**Every finding names a rule, declared or intrinsic.** A `semantic_property` or
`access_control` finding names the rule the contract *declared* for it. Every other
invariant now carries an *intrinsic* `ViolatedRule` whose id is the invariant's own
value and whose description is the one-sentence requirement the invariant enforces on
its own — a response is never a 5xx, carries a declared status code, matches the
declared schema and Content-Type, answers within the latency SLA, degrades cleanly
under chaos, honours a produced resource's state transition. Which invariants are
contract-declared is a single `frozenset`, `DECLARED_RULE_INVARIANTS`; every other
invariant is intrinsic **by exclusion**. Nothing about the origin is persisted: the
renderer and the report reconstruct declared-versus-intrinsic from the invariant
alone, showing a declared rule as a **Business rule** row (`<id> — <description>`,
with the id appended to the finding's label) and an intrinsic rule as a plain
**Rule** row spelling out the requirement, its id dropped because it would only
repeat the invariant.

### Rejected

- **Documenting the two tables.** Leaving the compiler's predicate/share table and
  the engine's refiner table as they were, with a note that they must be kept in
  step, is the shortcut a known problem does not deserve: two sources of truth for
  one concept, and no mechanism binding them.
- **Building the declaration in either layer.** Putting the whole `PhaseExtension` in
  the compiler would drag the engine's refiner up into `strategy_compiler`; putting
  it in the engine would drag the compiler's predicate and budget share down into
  `runtime/`. Either inverts a dependency. A neutral registry populated from a
  composition root keeps both layers reading, neither owning.
- **Registering from a subpackage `__init__`.** Wiring the built-in extension as an
  import side effect of a subpackage would make the registered set depend on which
  modules a run happened to import — the same trap explicit oracle registration
  ([ADR-036](#adr-036)) exists to avoid. A single composition root the package
  `__init__` calls once keeps the set one readable function.
- **String-equality suppression in the renderer.** Keeping intrinsic rules but having
  each renderer hide a rule whose id happens to equal its invariant's value would tie
  every renderer to a naming convention of the engine, silently, with nothing checking
  it. Naming the contract-declared invariants in one `frozenset`, mirrored by the
  report layer and gated against the engine's, makes the distinction explicit.
- **A persisted origin column.** Storing a per-finding "declared or intrinsic" flag
  would persist something already implied by the invariant, and could contradict it
  after a reword. The `frozenset` is the single source of truth; the origin is derived,
  never stored.

### Consequences

The semantic phase is now one declaration, and a second endpoint-conditional phase is
one more `PhaseExtension` registered from the composition root — no new table in
either layer. `refine_for_phase` reads the registry and applies the extension's
refiner, returning the assembled strategy unchanged for a phase with no extension.

Every finding — not just a semantic one — arrives with a `rule_id` and, on a
confirmed crash, a `rule_description`; the report document's `schema_version` moves to
**1.7** (the JSON fields are unchanged, but they are now populated on every finding).
Dedup and shrink outcomes are unaffected: an intrinsic id is constant per invariant, so
it adds nothing to a finding's identity, and the two status-code branches were already
separated by the status code the signature carries. This completes ADR-049's channel:
the rule is no longer inert for any oracle.

## ADR-056 — A request carries its path parameters, and the shared scope ranks the path zone lowest { #adr-056 }

**Status:** accepted · Extends [ADR-054](#adr-054), supersedes the path-parameter limitation of [ADR-048](#adr-048) · `models/runtime/execution.py`, `models/runtime/trace.py`, `runtime/http/injector.py`, `runtime/trace/recorder.py`, `runtime/trace/rehydrate.py`, `runtime/oracles/semantic/scope.py`, `runtime/oracles/semantic/declared.py`, `runtime/oracles/semantic/oracle.py`, `runtime/payload.py`, `runtime/fuzzers/semantic/zones.py`, `runtime/fuzzers/semantic/field_pairs.py`, `runtime/fuzzers/semantic/filtering.py`

### Context

The producer's vocabulary already lets a business rule name a path parameter — a
rule over `PATCH /users/{id}` may say `id > 0`. The compiled endpoint carries the
path zone, and generation draws it. But the drawn value only ever lived inside the
interpolated URL: `RequestBlueprint` held `headers`, `query_params` and `json_body`
as named fields, and the path segment folded into `url` as a percent-encoded string.
The semantic oracle flattened body, query and headers into one namespace and found
nothing named `id`, so a rule over a path parameter resolved to no value and stayed
undecided ([ADR-048](#adr-048)). The value existed at compile time and was lost at
URL interpolation.

### Decision

**The drawn path values travel with the request as a typed value.**
`RequestBlueprint.path_params` and `TracedRequest.path_params` hold the raw
path-parameter values as drawn — typed as drawn, not stringified — before URL
interpolation. The injector populates the blueprint from the payload's path zone;
the URL still carries the percent-encoded segment, so encoding is an **output
projection** of the same value, not the value itself. The recorder writes the field
into the trace and rehydration reads it back, so a replay rebuilds the same typed
path.

**The shared input scope adds the path zone at the lowest precedence.**
`ZONE_OVERRIDE_ORDER` becomes `(PATH, BODY, QUERY, HEADER)`, and
`flatten_input_scope` overlays the four zones in that order — so a name declared in
more than one zone resolves to the last listed, and PATH, listed first, has the
lowest precedence. The reason PATH ranks lowest rather than highest: a path
parameter is always present and always required, so ranking it highest would let it
silently shadow the data zone (body, query, header) a rule most plausibly
constrains. A path parameter therefore only decides a name that no data zone
declares. Path values enter the scope raw and typed — an `integer` path parameter is
judged as an `int` — while only headers are stringified, because a header is a
string on the wire. `resolve_declared_field` resolves the PATH zone too, so the
phase's numeric and field-pair constructors build violating and conforming path
values from the same scope the oracle reads (only the header zone is excluded from
the numeric constructor, its values being strings). `path_params` is a **required**
trace field: a trace recorded before it existed fails validation on load.

### Rejected

- **Reconstructing path values by matching the template against the URL.** The
  oracle could parse `/users/0` back against `/users/{id}` to recover `id`. This is
  fragile: percent-encoding, slashes inside a value and empty segments make the
  inverse ambiguous, and it would reconstruct a *string* where the rule needs the
  drawn type. Carrying the typed value is exact and free.
- **Ranking the path zone highest.** A path parameter is always present, so giving it
  top precedence would let it decide any shared name — shadowing the body, query or
  header field a rule most likely means. Lowest precedence keeps the path a
  tie-breaker for names no data zone claims.
- **Removing path parameters from the rule vocabulary.** Forbidding a rule over a
  path parameter would keep the scope simple at the cost of a legitimate, common
  constraint (`id > 0`), and would diverge the engine from the contract the producer
  is allowed to author.
- **An optional trace field.** Defaulting `path_params` to empty would let a trace
  recorded before the field load without it, hiding a pre-field trace behind a silent
  empty map instead of an honest validation error. The project is pre-release: traces
  are regenerated, not migrated.

### Consequences

A rule over a path parameter is now decidable: a `0` drawn for `id` on `PATCH
/users/{id}`, accepted with a 2xx, is a `SEMANTIC_PROPERTY` finding that cites the
declared rule, and the phase constructs violating and conforming path values instead
of leaving the rule to chance. Values that URL normalization would drop (`""`, `.`,
`..`) are filtered by the compiler, so an unsendable path never becomes a finding.
The canonical example of a rule the phase can never decide moves from a path
parameter to a **numeric header declared `integer`**: a header is stringified and
then dropped by declared-type conformance, so such a rule stays undetermined and only
the unfiltered valid arm generates. Existing traces regenerate rather than migrate.

## ADR-057 — Undecided business rules are reported as a per-endpoint diagnostic, not as findings { #adr-057 }

**Status:** accepted · Extends [ADR-048](#adr-048), builds on [ADR-044](#adr-044) · `runtime/oracles/verdict.py`, `runtime/oracles/registry.py`, `runtime/oracles/semantic/oracle.py`, `runtime/fuzzers/stateless/state.py`, `runtime/fuzzers/stateless/folding.py`, `runtime/fuzzers/stateless/__init__.py`, `runtime/runners/loop.py`, `runtime/findings/stats.py`, `models/runtime/results.py`, `models/runtime/stats.py`

### Context

The semantic oracle evaluates every declared business rule against each accepted
(2xx) response, and its evaluator is total: a rule that references a field the
request or response did not carry, or a value the declared type rules out, yields
`UNDETERMINED` rather than raising, and an undetermined root is deliberately never
a finding — an undecidable rule must not accuse the API ([ADR-048](#adr-048)). The
common case is a rule that reads a header numerically while the header is declared
`integer`: a header is a string on the wire and a wrong-typed value is dropped from
the scope, so the comparison can never see a number.

The cost was silent. An undetermined rule and a satisfied rule looked identical from
outside the oracle, so a rule that was *never* decidable — its field never came
back, or its type made it undecidable in principle — degraded silently: the run
reported a clean endpoint and no one learned that a declared rule had never once
been checked. That is exactly the kind of unmeasured gap the package's counters
exist to make visible.

### Decision

**The oracle observes; a run reports the rules it could never decide, per
endpoint.** As it walks an endpoint's rules the `semantic_property` oracle
classifies each: decided when its root evaluates to a boolean either way, undecided
when it evaluates to `UNDETERMINED`. The split rides the verdict as a
`RuleDecisions(decided, undecided)` and the ordered pipeline merges every oracle's
split into the one `OracleReport(violations, rule_decisions)` that `check_response`
returns — a single pipeline result object rather than a second return channel. Both
declared rule classes are covered by the same mechanism: an input constraint judged
against the flattened request and a response invariant judged against the body.

Stateless exploration folds each response's decisions into a per-endpoint
`RuleDecisions`, and at the end of the endpoint reports `never_decided` — the rules
undecided on some response and decided on **none** (`undecided - decided`). A rule
decided on even one response is cleared retroactively; a rule the oracle never
evaluated (an endpoint with no 2xx) is not counted, because it was never observed.

The result is a **diagnostic, not a finding**: the run's status and its findings are
unchanged. It travels the same path a starved identity does — `ExplorationOutcome`,
the run loop's per-endpoint merge, `EndpointStats.undecided_rules` (sorted rule ids),
the `undecided_rules` storage column, report schema **1.8**, and the run detail and
live fuzz views — and it is populated only by the modes that run the stateless
fuzzer's full accounting, **stateless** and **performance**. Stateful, replay, auth
and resilience leave it empty, and shrink re-sends never contribute.

### Rejected

- **Counting undecidable rules in the generation phase.** The compiler knows a rule's
  declared types and could flag "this rule can never hold on the wire" before a run.
  But the generation phase never sees a response, so it cannot tell a rule that is
  undecidable *in principle* (a numeric header) from one that is merely undecided *so
  far* because the field has not yet appeared. The distinction the diagnostic reports
  — undecided on some response, decided on none — only exists after execution.
- **One finding per undecidable rule.** Emitting a finding would put an undecidable
  rule in the crash tables and count it against the run's status. But it is not a
  defect in the target: the API did nothing wrong, and the rule may be undecidable
  because of the contract, not the service. A finding would inflate the funnel with
  something no reproducer can shrink.
- **A bare counter without names.** "3 rules undecided" tells a reader something is
  wrong but not which rule to review. The rule id is the actionable part — it points
  at the exact declared rule and the field it names — so the diagnostic carries the
  sorted ids, not a count.
- **Listing every rule an endpoint never evaluated.** Reporting rules on an endpoint
  that returned no 2xx would drown the signal: those rules were not undecidable, they
  were simply never reached, and their absence is already visible as the endpoint's
  missing successful responses. Only rules the oracle actually tried and could not
  decide are reported.

### Consequences

A rule that can never be checked is now visible instead of silent: the numeric-header
rule, and any rule whose field never comes back, is listed under the endpoint that
declared it, in the fuzz summary, `inspect`/`history` and `report.json` at schema
1.8. The signal is honest by construction — a rule decided even once drops off, and a
rule never evaluated never appears — so a non-empty list always means "declared,
tried, undecidable here". The counter costs one merged frozenset per endpoint and one
nullable JSON column; a run that declares no rules, or runs in a mode that does not
account for them, carries an empty list and pays nothing.

---

## ADR-058 — Endpoints with declared side effects are held back by a safety guard, not fuzzed { #adr-058 }

**Status:** accepted · Superseded in part by [ADR-102](#adr-102), [ADR-196](#adr-196) · `runtime/safety_guard.py`, `runtime/__init__.py`, `models/runtime/execution.py`, `models/runtime/stats.py`

### Context

A producer's `EndpointRisk` already declares whether an endpoint writes
(`write_operation`) or reaches past the API with an effect that cannot be undone
(`external_side_effects`). Until now the engine fuzzed every compiled endpoint
the same way, so a run against a live API could send a real payment, delete a
real record or fire a real webhook, and there was no in-engine way to say
"explore everything except the endpoints that hurt to touch". Sending fewer
requests is not the answer: one destructive request is one too many.

### Decision

**A safety guard partitions the run's endpoints before dispatch.**
`partition_by_safety` runs once in `engine.run()` — after the risk ordering,
before the shared HTTP client opens — and splits the ordered endpoints into a
`probed` set and a `held` set. A `RiskFlag` holds an endpoint out of the modes
where its harm is real: `external_side_effects` out of **every**
request-generating mode (`stateless`, `performance`, `resilience`, `auth`,
`stateful`), `write_operation` out of `performance` and `resilience` only.
`replay` is exempt from both, because it re-sends a recorded trace rather than
generating requests. `RiskFlag`'s declaration order is precedence, so an
endpoint carrying both flags is held for the stronger, less reversible reason.

The runners are untouched — they only ever receive the probed set, so no runner
carries safety logic and no mode can forget it. A held endpoint is not dropped
from the accounting: `record_held_endpoints` folds each one into
`RunStats.by_endpoint` as a zero-request `EndpointStats` whose `held_back_by`
names the flag, so it stays visible in the report, the storage column and the
live summary. The guard is a **policy**, not an engine-stability setting:
`ExecutionConfig.allow_side_effects` (the `--allow-side-effects` flag, default
off) lifts it, and it is persisted with the run's recipe so a re-run inherits
the operator's decision.

### Rejected

- **Documenting the risk flags as accepted-but-inert.** Carrying
  `write_operation`/`external_side_effects` on the contract while the engine
  fuzzed the endpoint anyway would leave the most dangerous run behaviour to a
  note no operator reads. A declared risk the engine can act on must change what
  the engine does.
- **Holding only the load families back for an external side effect.** Dropping
  just the `performance`/`resilience` batteries would still let `stateless`,
  `auth` and `stateful` send a real, irreversible request. An external side
  effect is unsafe in every mode, so it is held out of all of them.
- **Two separate permissions, one per flag.** A second knob doubles the surface
  for a distinction an operator rarely wants: someone who accepts real writes
  almost always accepts them for the whole run. One permission that lifts the
  whole guard is the proportionate control — the two flags already differ in
  *which* modes hold them, which is where the real distinction lives.
- **A run-level list of endpoints to skip.** A hand-maintained exclusion list
  would drift from the contract and duplicate what `EndpointRisk` already
  declares per endpoint. The producer that knows an endpoint writes is the right
  place to say so, once, in the contract — a per-endpoint flag, not a separate
  list to keep in sync.

### Consequences

A run against a live service no longer fires a producer-flagged destructive
request unless the operator opts in. The guard is one partition at the engine's
entry point, costing one flag check per endpoint and a zero-request row per held
endpoint. One edge is explicit: in `auth` mode a held endpoint that another
endpoint's owner-only check depends on breaks that link, and the run fails with a
typed `AccessLinkError` naming the missing producer rather than silently skipping
the check — the operator lifts the guard with `--allow-side-effects` to run it.
`replay` stays faithful: it reproduces exactly what a prior run sent, so a trace
recorded with the guard on carries the held endpoints' absence unchanged.

## ADR-059 — Invalid credentials are declared not fabricated, a replay stops on a dead target, and a TLS half-close is not applicable { #adr-059 }

**Status:** accepted · Superseded in part by [ADR-105](#adr-105) · `models/runtime/execution.py`, `models/runtime/access.py`, `runtime/runners/auth/`, `runtime/oracles/access_control.py`, `runtime/http/liveness.py`, `runtime/replay/fidelity.py`, `runtime/runners/replay.py`, `runtime/runners/resilience/raw_socket.py`

### Context

Three execution gaps surfaced once the engine ran against live services, each a
place where the engine assumed more than the world guaranteed.

An `authenticated` endpoint was probed with a single anonymous request. That
proves the endpoint refuses *no* credential, but not that it refuses a *bad* one
— an expired, revoked or garbage token a real client would present. The engine
had no honest way to obtain such a token: fabricating one (mangling a valid
header, inventing a signature) tests the target against a credential the operator
never authorized and reports a "bypass" that may just be a malformed request the
server rightly 400s.

A replay always ended `completed`. It re-sent every recorded request in order
even when the target had stopped answering, so a service that fell over mid-replay
produced a wall of timeout results, a fidelity verdict computed against a target
that was no longer there, and no signal that the run itself was untrustworthy.

The mid-request-close resilience attack performs a TCP half-close (`write_eof`)
so the server's real reaction to a truncated request is observed. TLS cannot
half-close. The transport used to catch the resulting `NotImplementedError` and
fall back to a full close, which produced `connection_dropped` findings that were
artefacts of the client closing the socket, not of the server degrading — a false
positive over every `https://` target.

### Decision

**Invalid credentials are declared in config, and one derived view of valid
identities feeds every consumer.** `Identity` carries a `credential`
(`CredentialKind`, default `valid`); an `--identities` entry sets
`credential = "invalid"` with the headers of a token the operator knows the target
must reject. `ExecutionConfig` exposes `valid_identities` and `invalid_identities`
as derived views over `identities`, and every identity consumer — owner selection,
role holders, the stateless/performance budget split, stateful rotation — reads
`valid_identities` rather than filtering at each site. Only the auth runner sends
under an invalid identity: the `authenticated` planner crosses the anonymous
request *and* each invalid identity, records their labels on the
`AccessExpectation` (`invalid_labels`, accepted only under that policy), and a 2xx
under one is an `access_control` finding on the same `authenticated` rule naming
that identity. `owner_only` and `role_only` cross invalid identities as ordinary
non-privileged callers, flagged by their existing rules. The runner's precondition
now requires at least one valid identity, raising a typed `AccessIdentityError`
otherwise.

**A replay stops when a confirmed target failure means the target is down, and
its trace is a prefix.** A `TargetLivenessMonitor` watches the result stream: a
streak of target failures (`timeout`/`availability`) reaching `MAX_INFRA_FAILURES`
fires one liveness probe (`HEAD` to the base URL). A dead target ends the replay
`aborted` (`target_down`); a live one ends it `truncated` (`infrastructure_abort`);
either stops re-sending. A request never sent is no evidence and neither advances
nor clears the streak. The produced trace is then a prefix of the recording, so
`assess_fidelity` compares only the prefix and its level describes the prefix
alone, the truncation record travels in the trace, and the CLI rules every
recorded defect past the prefix `inconclusive`.

**A TLS half-close is decided statically as not applicable.** Over an `https://`
base URL the raw-socket transport checks, before it takes a slot or opens a
socket, that the attack requires a half-close and returns an `unsendable_request`
result with the detail "mid-request close is not applicable over TLS: the
transport cannot half-close" — the same shape as an unsupported scheme. No finding
is produced, the request counts as infrastructure in the endpoint's stats, and the
former full-close fallback is gone. Over `http://` nothing changes.

### Rejected

- **Fabricating an invalid credential in the engine.** Mutating a valid token or
  synthesizing a bad one tests the target against a credential the operator never
  authorized and cannot distinguish a real bypass from a server rejecting a
  malformed request. The operator declares the token they know is invalid; the
  engine only crosses it.
- **Filtering identities by credential kind at each call site.** Re-deriving "the
  valid ones" in owner selection, role holders, the budget split and stateful
  rotation would scatter the same rule across the runner and let one site forget
  it. One derived view on `ExecutionConfig` is the single source every consumer
  reads.
- **A replay that always completes, or a post-hoc detection.** Re-sending a dead
  target's whole trace yields meaningless results and hammers a service already
  down; deciding "was it down?" only after the fact keeps sending in the
  meantime. Stopping on a confirmed failure, with an explicit prefix and
  inconclusive verdicts past it, reports what actually happened.
- **A full-close fallback or a new diagnostic field for TLS.** Falling back to a
  full close manufactures `connection_dropped` findings that are the client's
  doing, not the server's; adding a field to mark them would ask every downstream
  reader to special-case a case that should never have produced a finding. An
  attack that cannot be delivered over the connection is `unsendable_request`,
  the shape the transport already uses for a request it will not send.

### Consequences

The auth mode now proves an authenticated endpoint rejects a bad credential, not
only that it refuses anonymity, and the finding names the offending identity with
the credential redacted. A run whose identities are all invalid has no valid pool
and fails fast with `AccessIdentityError`. A replay is trustworthy when the target
dies under it: its status says `aborted` or `truncated`, its header shows the
count of requests not re-sent, and the defects it could not re-observe are
`inconclusive` rather than silently dropped or falsely cleared. The JSON report
schema is unchanged — status and truncation already flowed through it. Resilience
runs over `https://` no longer report a false `connection_dropped`; the
mid-request-close attack contributes an infrastructure count instead of a finding
there, and runs unchanged over `http://`.

## ADR-060 — A crash report's response body is redacted by field name, and a confirmed finding's identity is fixed where it is confirmed { #adr-060 }

**Status:** accepted · Superseded in part by [ADR-103](#adr-103), [ADR-152](findings.md#adr-152) · `runtime/findings/redaction/sanitize.py`, `runtime/findings/constants.py`, `runtime/findings/materializer.py`, `runtime/fuzzers/stateful/supervisor.py`, `runtime/findings/assembler.py`, `models/runtime/results.py`

### Context

A `CrashReport` is a shareable artifact: it is persisted, rendered into the JSON
and HTML reports, and shown by the crash inspector. Its `response_body` is
captured verbatim from the target, and a target hands back credentials — a login
endpoint returns a `token`, a 5xx echoes the request that carried a `password`, a
session endpoint mirrors a `cookie`. Request headers and the request payload were
already redacted at the single point where a report is assembled; the response
body was not, so a secret the API returned reached the database, the report file
and the inspector in the clear.

Fixing this ran into a second, subtler problem. A finding's identity is a
`FindingSignature`, and part of that signature is a *fingerprint of the response
body's shape* — each field mapped to its JSON type. A confirmed finding's
signature used to be re-derived from the report's response body. Redacting that
body first would change the fingerprint: a non-string secret (a numeric
`session_id`, say) replaced by the string `***` flips a field's type, and the
flaky-reconciliation step — which drops a flaky finding once a confirmed report
already stands for it — would no longer recognize its own confirmed twin.

### Decision

**Redact the response body by field name, in the materializer, and nowhere else.**
`sanitize_response_body` walks a parsed JSON body and replaces the value of any
sensitive field with `***`, at any nesting depth, through objects and arrays of
objects alike. Two sources supply the names: a built-in table,
`SENSITIVE_BODY_FIELDS` (`password`, `token`, `access_token`, `refresh_token`,
`id_token`, `secret`, `client_secret`, `api_key`, `authorization`, `cookie`,
`session`, `session_id`, `private_key`), and the endpoint's own declared
`sensitive_fields` — of which only the last path segment is used, because a
response has no request zones to qualify. Matching is **exact after
normalization**: a name is case-folded and stripped of `_` and `-`, so
`accessToken`, `access-token` and `access_token` all match `access_token`. There
is no suffix, substring or shape matching. The walk builds a new body and never
mutates its input.

**Fix the confirmed finding's identity where the finding is confirmed, not from
its report.** The stateful supervisor records a `confirmed_signatures` list at the
moment it confirms a defect, carried on `StatefulExplorationOutcome`, and
flaky reconciliation compares those signatures directly rather than re-deriving a
signature from the (now redacted) report body. Redaction can therefore never move
a finding's identity.

### Rejected

- **Redacting when persisting, or when rendering the report.** Either would let
  the raw secret reach a store the redaction does not cover: redacting only on the
  way to the database still leaves it in an in-memory report the inspector prints,
  and redacting only at render time leaves it in the database row. Redacting once,
  where the report is assembled, covers every downstream consumer by construction.
- **Shape heuristics such as JWT detection.** Recognizing a secret by what its
  value looks like is non-deterministic at the edges: it both misses secrets in an
  unexpected format and false-positives on an unrelated field that happens to look
  like a token, and the same run could redact a field one time and not the next.
- **Suffix or substring matching.** Matching `*_token` or `*key` would swallow
  `next_page_token`, `sort_key` and other innocuous fields whose values are exactly
  the debugging detail a crash report exists to show.
- **Redacting the trace.** The trace is the replay recipe: it must re-send what
  the run actually put on the wire, byte for byte. Rewriting a value in it would
  break verbatim replay, and its request bodies are generated data while its
  credential headers are already omitted by name.
- **A type-preserving placeholder, or a stored fingerprint on the report, to
  protect identity.** A placeholder that mimicked each value's type to keep the
  fingerprint stable would leak the value's shape and complicate the redactor for
  a problem that the identity fix already removes; storing a pre-computed
  fingerprint on the report to read back later would add a redundant field whose
  only job is to paper over deriving identity from a mutated body. Taking the
  signature where the finding is confirmed needs neither.

### Consequences

A secret the target returns no longer leaves the engine in the clear: the stored
finding, the JSON and HTML reports, and `inspect --crash` all show `***` for a
sensitive field, at any depth. The report schema is unchanged — only values
change, not the shape — so nothing downstream needs to migrate. Because a
confirmed finding's signature is now taken where it is confirmed, before report
deduplication, the flaky twin of a report that dedup folded into another is
reconciled too, where before it could slip through. One residual exposure remains
by design and is documented as such: a value captured from a response through a
state link is re-sent verbatim on replay, so a producer that captures a secret
into a bundle carries it in the trace.

## ADR-061 — Latency degradation under load is a concurrency ladder on the performance options, anchored on a real request { #adr-061 }

**Status:** accepted · Superseded in part by [ADR-145](#adr-145) · `models/runtime/options.py`, `models/runtime/stats.py`, `runtime/runners/performance/ladder.py`, `runtime/runners/performance/degradation.py`, `runtime/runners/performance/runner.py`, `runtime/runners/performance/constants.py`, `models/runtime/crash_report.py`, `runtime/oracles/rules.py`

### Context

The performance mode scaled request **volume** against a single, fixed latency
SLA: it asked *"is every response under this threshold?"* and nothing more.
Nothing in the engine compared latency **across load levels** — the failure mode
where an endpoint is fine when idle and collapses under concurrency was invisible.
An SLA cannot express it: a threshold that passes at one request in flight passes
at fifty, and one that fails at fifty fails at one; neither says *latency grew
because the load grew*. Answering that needs at least two measurements at
different concurrencies and a comparison between them — a shape the per-response
SLA oracle structurally cannot produce.

### Decision

**Model the load progression as a value object on the performance options.**
`ConcurrencyLadder` — a frozen `steps` tuple validated strictly increasing with at
least two entries, plus a `tolerance` ratio — hangs off
`PerformanceOptions.concurrency_ladder`. Absent, the mode is unchanged; present,
it drives a ladder run.

**Run each endpoint's valid phase once per step, at exactly N requests in flight,
through the run's own connection pool.** A step temporarily caps the shared
orchestrator's concurrency at that step's level, so "N in flight" is enforced by
the same pool that governs every other mode rather than a parallel executor. Each
step's budget is a stable floor rounded up to whole batches of `N × identities`,
so every identity's share is a whole number of full-concurrency batches and the
p95 is measured on enough samples to be meaningful. (Superseded in part by
[ADR-145](#adr-145): a step sends a fixed 120 samples times the load factor,
whatever the split.)

**Judge each step against the first, and anchor the finding on a real request.**
The first step is the baseline; a later step degrades when its p95 exceeds the
baseline p95 by more than the tolerance. Percentiles are **nearest-rank**, so the
step's p95 is an observed sample — the runner keeps the actual `ExecutionResult`
at that index and anchors the `LATENCY_DEGRADATION` finding on it, with a synthetic
`{"concurrency_step": N}` reproducer naming the step. The invariant carries an
intrinsic rule (`runtime/oracles/rules.py`): *"a clean response's latency must not
grow with concurrency beyond the run's tolerance."* (Superseded in part by
[ADR-145](#adr-145): a step is judged against the baseline's p95 scaled by its
concurrency, and a degradation is confirmed by a second measurement.)

**Record the full measurement as per-endpoint stats.** Every completed step lands
on `EndpointStats.load_profile` as a `LoadStepStats` (its concurrency, its latency
distribution, its degraded verdict). The profile is the record of what happened;
the finding only points into it.

### Rejected

- **A per-response oracle, like the latency SLA.** An oracle sees one response at
  a time and cannot see an aggregate across a step, let alone across steps. The
  degradation verdict is a comparison of two distributions — it has no meaning at
  the granularity an oracle judges.
- **A new finding shape for aggregate results.** Introducing a distinct
  aggregate-finding type would fork the findings pipeline — its own dedup,
  materialization, persistence and reporting — for a single case. Anchoring the
  degradation on the real request at the step's p95 lets it flow through the
  existing `RawFinding` → report path unchanged.
- **A field on the crash report naming the degraded step.** The `load_profile`
  already names every step and its verdict; a redundant field on the report would
  duplicate what the per-endpoint stats hold and drift from it.
- **Measuring drift over time or hunting resource leaks.** Latency creep across a
  long soak, or leaked connections and memory, need long runs and their own
  statistical machinery; they are a different question from *does concurrency slow
  this endpoint down*, and out of scope here.

### Consequences

The run report schema moves to **1.10**: each `endpoints[]` entry gains an additive
`load_profile`. Storage gains a `run_endpoint_stats.load_profile` JSON column, and
the analyses table's `stateful_config` becomes `execution_options` — the effective
options of **any** execution mode, not just stateful — so a performance run's
ladder is persisted with its recipe. The engine facade exports `ConcurrencyLadder`,
`LoadStepStats` and the typed `ConcurrencyLadderError`, raised before any request
when a step exceeds the run's `max_concurrency` or an endpoint funds no valid
baseline (superseded in part by [ADR-145](#adr-145): only the first remains). Leaving the ladder unset changes nothing: the flat load run, an empty
profile, no degradation findings.

---

## ADR-062 — The engine exposes its own typed observer and cancellation token; a listener adapts them to the protocol { #adr-062 }

**Status:** accepted · `models/runtime/cancellation.py`, `models/runtime/observer.py`, `models/runtime/events.py`, `models/runtime/run_signals.py`, `models/runtime/run_status.py`, `models/runtime/trace.py`, `runtime/progress/constants.py`, `runtime/progress/emitter.py`, `runtime/progress/facts.py`, `runtime/__init__.py`

### Context

A long run gives a caller no way to stop it and no way to see inside it. Both are
needed: an interactive frontend must let a user abort a fuzz that is taking too
long, and it must paint progress while it runs. Yet the engine is a black box the
frontend never imports — the wire between them is a separate protocol — so the
engine cannot depend on that protocol's event shapes, its cancellation mechanism
or its transport. Whatever the engine exposes has to be self-contained and stay
meaningful to an in-process caller that speaks no protocol at all.

### Decision

**Two signals, each a Protocol the engine owns, each defaulting to a Null Object.**
Cancellation is a `CancellationToken` — one read-only `cancelled` property that
never raises — and watching is a `RunObserver` — one `on_event(event)`. The caller
holds a `CancellationSource` (the write side, `cancel()`), and hands the run only
its `token` (the read side); the run can never cancel itself. Absent either
signal, `run` wires `NULL_TOKEN` (never cancelled) or `NULL_OBSERVER` (swallows
every event), so no downstream path needs an `if observer is not None`, and a run
nobody watches builds no emitter and computes no counters.

**Events are frozen value objects discriminated by `kind`.** Each of the nine is a
slotted frozen dataclass carrying a `ClassVar` `EventKind`, and `RunEvent` is their
union. A listener switches on `kind` — a `StrEnum` — and never guesses a type;
adding an event is a new class in the union, not a new parameter anywhere.

**Cancellation is a value, never an exception.** A polled token that has tripped
becomes a `TruncationRecord` with reason `cancelled`, carried back on the trace
exactly like a budget or target-down cut. Inside stateless exploration the cut is
**sticky**: `mark_cancelled` sets it only when no earlier cut is present, and the
shrinker gates on the token immediately before its next send, so a cancelled
minimization abandons the finding rather than confirming it. Nothing is thrown to
unwind the run.

**A cancelled run is an honest result.** It returns a full `EngineRunResult` whose
`status` is a distinct `RunStatus.CANCELLED`, its findings not yet confirmed
counted `unverified`, no request sent after the mark, and the shared HTTP client
closed. The status says the caller stopped the run; it makes no claim about the
API. Cancellation **outranks** a soft budget or deadline cut but **not** a
confirmed dead target: a liveness probe or an all-breakers-open verdict is a fact
about the world and stands over a cancellation that arrived beside it.

**The waits are chunked.** The HTTP backoff and the replay pacer sleep through
`wait_chunks`, steps of at most `CANCELLATION_POLL_INTERVAL_S`, so a cancel is
noticed within that window instead of at the end of a full delay.

**Both signals travel as one `RunSignals` carrier**, built once by `run` and passed
down the `RunRequest`, so a runner takes a single value rather than two parameters
threaded everywhere. Behind `progress` sits a `ProgressEmitter` that forwards a
fact untouched and throttles a `tick` to `MIN_TICK_INTERVAL_S`, holding the run's
clock and its `sent`/`total`/`findings` counters.

### Rejected

- **Killing the run's thread.** A hard kill leaves the HTTP client, the trace and
  the counters in an arbitrary state — no honest result, no clean close. Reading a
  flag between units of work stops the run at a point where its record is
  consistent.
- **A callback per HTTP request.** At thousands of requests a second it would flood
  the listener with events carrying nothing the throttled counter does not already
  hold. Events fire at folding boundaries; the counter is a state snapshot, not a
  log.
- **Importing the protocol's event and cancellation types.** It would couple the
  engine to the wire and invert the dependency the black-box boundary exists to
  keep out. The engine owns plain in-process types; the listener maps them.
- **Signalling a cancelled run with `None` or an exception.** `None` erases the
  partial trace and counters the caller may still want; an exception forces every
  caller into a `try` for an outcome that is normal, not a failure. A cancelled run
  is a first-class terminal status.
- **An `asyncio.Event` tied to the engine's event loop.** Cancellation must be set
  from any thread — a signal handler, a UI thread — without reaching into the
  bridge loop the engine runs HTTP on. A `threading.Event` behind the source is
  loop-agnostic and safe to set from anywhere.

### Consequences

The facade exports the cancellation and observer surface — `CancellationSource`,
`CancellationToken`, `RunObserver`, `RunEvent`, `EventKind`, `TargetDownVerdict`
and the nine event classes — and `run` gains keyword-only `cancellation` and
`observer` parameters, both defaulting to their Null Object. `RunStatus` gains a
`cancelled` member and `TruncationReason` a `cancelled` reason. A caller that wants
neither is unaffected: the defaults make watching and stopping free. The CLI's
listener maps each event to a `progress` notification and derives what the engine
does not know — an endpoint's short number, a finding's stable id and severity, and
the narrowed wire status — so a new event never touches the protocol's routing.

---

## ADR-065 — The stateful suppression key carries the response status code, and progress ticks every executed step { #adr-065 }

**Status:** accepted · Superseded in part by [ADR-163](runners.md#adr-163) · `runtime/fuzzers/stateful/violation.py`, `runtime/fuzzers/stateful/rule.py`, `runtime/fuzzers/stateful/probes.py`, `runtime/findings/deduplicator.py`, `models/runtime/findings.py`

### Context

A stateful run re-executes each candidate sequence many times as Hypothesis
shrinks it, so the same defect surfaces over and over. The machine suppresses a
defect it has already reported by keying it on a coarse `Signature`: where the
step broke (method and path), the invariant, the identity it was sent as, and the
rule the oracle named. Two things about that key were wrong.

The `Signature` left out the **response status code**, yet the findings layer
downstream already treats the status as part of a defect's identity: both
`ReportKey` (the crash-report dedup key) and `FindingSignature` (the grouping key
for flaky and unverified findings) carry `status_code`. The suppression key was
therefore *coarser* than the finding key it feeds — an endpoint breaking the same
invariant under the same rule and identity but answering `401` on one pass and
`500` on another is two distinct defects to the findings layer, but the stateful
machine suppressed the second as a duplicate of the first. A real second defect
went unreported.

Separately, the progress counter moved only **once per completed pass**. A pass
that chains many requests left the counter frozen for its whole duration, so an
observer watching a long sequence could not tell a slow run from a stuck one.

### Decision

**The suppression `Signature` carries the status code, so it agrees with the
findings layer on what makes a defect distinct.** Its fields are the method, the
path, the invariant, the response status code, the identity label and the rule id
— the same axes `FindingSignature` uses. The same endpoint, invariant, rule and
identity failing with two different status codes now yields two findings, one per
status, instead of one swallowing the other.

**The response body is deliberately not part of the key.** A body varies between
re-executions of the same logical defect — timestamps, generated ids, echoed
input — so keying on it would treat one defect as many and defeat suppression
entirely. The status code is stable across re-executions of the same defect and
distinguishes genuinely different ones; the body does neither.

**Progress ticks on every executed step and every transition probe**, on top of
the existing per-pass tick. Each request the machine sends — a rule step and a
transition probe alike — records its result and advances the counter, so the
counter tracks work within a pass rather than only at its boundary. The
`ProgressEmitter` still throttles what an observer receives to one tick per
`MIN_TICK_INTERVAL_S`, so the extra ticks keep the run's own count truthful
without flooding a listener.

### Rejected

- **Keying suppression on the response body.** The body is the least stable thing
  about a re-executed defect; a key that includes it never matches its own earlier
  occurrence, so nothing is ever suppressed and the shrinker re-reports the same
  defect on every pass.
- **Leaving the suppression key coarser than the finding key.** If the two keys
  disagree on what "distinct" means, a defect the findings layer would count as new
  is silently dropped upstream before it reaches that layer. The two must define
  identity the same way; the status code is where they differed.
- **Ticking once per pass only.** The counter freezes for the length of a long
  sequence, and an observer cannot distinguish progress from a hang. A per-step
  tick keeps the count moving with the work.
- **Emitting one event per request with no throttle.** At the rate a sequence
  sends, a raw per-request event carries nothing the throttled counter does not
  already hold. The emitter collapses ticks inside the throttle window, so a
  per-step tick is safe.

### Consequences

A stateful run now reports one finding per distinct status code for the same
endpoint, invariant, rule and identity, consistent with the crash-report and
finding-group keys. Progress advances within a pass, not only at its end, while an
observer still sees at most one tick per throttle window. Nothing about the coarse
key beyond the added status field changes, and the body remains outside it.

## ADR-066 — The stateful mode shares the liveness monitor and cuts a dead target run-wide in one streak, with the verdict carried in the outcome { #adr-066 }

**Status:** accepted · Refined by [ADR-223](#adr-223) · `runtime/http/liveness.py`, `runtime/fuzzers/stateful/liveness_watch.py`, `runtime/fuzzers/stateful/collector.py`, `runtime/fuzzers/stateful/probes.py`, `runtime/fuzzers/stateful/rule.py`, `runtime/fuzzers/stateful/supervisor.py`, `runtime/fuzzers/stateful/truncation.py`, `runtime/runners/stateful.py`, `models/runtime/results.py`

### Context

The stateful mode concluded a target was down only once **every** rule endpoint's
own circuit breaker had opened, and it never probed the target itself. Each
endpoint's breaker needs `MAX_INFRA_FAILURES` failures to open, so against an
unreachable target the run paid that streak once per endpoint before it could
cut — for a nineteen-endpoint contract, nineteen full streaks. Measured against a
dead target with a two-second timeout, that was 194.7 s over 95 requests, with no
liveness probe ever sent.

The stateless fold and the replay had already solved the same problem: a shared
`TargetLivenessMonitor` counts one streak of target failures and, at the
threshold, fires a single `HEAD` probe that tells a dead target from a live one.
The stateful mode simply did not use it. It also cancelled coarsely — it read the
cancellation token only between passes, so a pass in flight kept sending after the
mark, a full timeout per step against a dead target.

A second, subtler defect lived in the monitor. Once its streak reached the
threshold and a probe resolved it, the streak stayed at the threshold, so a caller
that kept running re-probed on every following failure instead of waiting for a
fresh streak.

### Decision

**The stateful mode feeds the one shared monitor through a run-wide watch.** A
`LivenessWatch` Protocol with a `RunLivenessWatch` implementation (wrapping the
shared `TargetLivenessMonitor`) and a `NULL_WATCH` null object is composed onto the
`StatefulCollector`, next to the per-endpoint breaker, and fed from the collector's
single `record` point. Both send sites — the rule step and the transition probe —
ask the collector one question, `is_send_blocked(endpoint_id)`: the run stopped
(cancelled, or a confirmed dead target) or this endpoint's own breaker is open. A
dead target therefore costs at most `MAX_INFRA_FAILURES` requests plus **one**
probe for the whole run, instead of one streak per endpoint. A pass in flight
drains as no-op steps and the supervisor stops between passes.

**A run-wide cut wins over a breaker-derived one and names the endpoint of the
request that completed the streak**, mirroring the stateless fold, because it
happened first. The two `TARGET_DOWN` verdicts stay distinct and both reachable:
`LIVENESS_PROBE_FAILED` when the run-wide probe confirmed it, and
`CIRCUIT_BREAKERS_OPEN` for a reachable base URL whose rule endpoints all broke — a
gateway up with its backends down. A probe that answers does not halt the run: the
target is alive, the streak resets, and the breakers stay in charge.

**The verdict travels in the runtime-only outcome, not in the persisted record.**
`StatefulExplorationOutcome.target_down_verdict` carries it and the runner
announces the verdict the outcome holds; `TruncationRecord` is unchanged, because
it is persisted and the CLI reads its `endpoint_id`.

**The monitor's streak restarts after a probe resolves it.** A streak that a probe
already adjudicated starts over on the next failure, so an alive target is not
re-probed on every following failure. The `streak` still reads the threshold
immediately after the verdict — the value the replay reports — and rolls back only
when the next failure arrives.

**Cancellation is read on every send.** The collector gates each send on the
token, a streak completed by the request in flight never probes once the run is
cancelled (the rule the stateless fold and the replay already follow), and a
cancellation arriving during the last pass is sealed `cancelled`. A confirmed dead
target is still kept over a later cancellation.

### Rejected

- **A third copy of the streak logic in the stateful mode.** The monitor already
  expresses "a streak of target failures, then one probe"; a hand-rolled stateful
  copy would be a third implementation to keep in step with the stateless fold and
  the replay, and the first to drift.
- **Absorbing the stateless fold's copy into the shared monitor as well.** The
  stateless fold's cut is not the same shape: it would force the monitor to grow a
  per-endpoint streak, a second streak over consecutive 500s, a different probe that
  re-sends the last known-good request rather than a bare `HEAD`, live event
  emission, and cutting by raising an exception. Folding all of that into one
  monitor would make it a catch-all rather than the single-question object the
  stateful mode and the replay need; the fold keeps its own, richer cut.
- **Putting the verdict in `TruncationRecord`.** The record is persisted and read
  back by the CLI, which needs only the reason and the endpoint; adding a
  presentation-time verdict to a stored shape would couple persistence to how a run
  is announced. The verdict is runtime-only, so it rides the outcome instead.

### Consequences

Against a dead target the stateful mode now cuts in one streak plus one probe:
re-measured on the same nineteen-endpoint scenario with a two-second timeout, 13.7 s
over 5 requests and a single probe, down from 194.7 s over 95 requests and none. A
cancelled stateful run stops sending at the mark rather than at the pass boundary,
and never probes. Both target-down verdicts remain reachable, so a run tells apart
a base URL that is truly down from a gateway whose backends are. The persisted
truncation record is unchanged, and the shared monitor now serves the replay and
the stateful mode from one implementation.

## ADR-068 — The sequential runners detect a dead target between endpoints through a shared per-batch watch, and the monitor can abandon a probe in flight { #adr-068 }

**Status:** accepted · `runtime/http/liveness.py`, `runtime/runners/target_watch.py`, `runtime/runners/loop.py`, `runtime/runners/resilience/runner.py`, `runtime/runners/auth/runner.py`, `runtime/runners/replay.py`, `runtime/fuzzers/stateful/supervisor.py`

### Context

The resilience and auth runners had no dead-target detection at all. Each walks
every endpoint sequentially, dispatching that endpoint's batch — the chaos battery,
or the identity crossings — concurrently. Against a target that no longer answers,
both walked **every** endpoint, paying a full timeout on each batch, and then
reported the run `completed`; a test even asserted a resilience run is always
completed. Measured against a nineteen-endpoint contract behind a dead target,
that was 230.4 s over 285 requests across all nineteen endpoints, `completed`, with
no truncation and no probe ever sent.

The stateless fold, the replay and the stateful mode already share a
`TargetLivenessMonitor` that counts one streak of target failures and, at the
threshold, fires a single `HEAD` probe. The two sequential runners simply did not
use it. Separately, the monitor's probe was awaited unconditionally: a probe
already in flight ignored the run's cancellation token and held the run for the
probe's whole timeout.

### Decision

**The sequential runners share the monitor through a per-batch `TargetWatch`.**
`TargetWatch.for_run(orchestrator, request)` composes the shared
`TargetLivenessMonitor` wired to the run's orchestrator and cancellation token, and
`observe_batch(batch, endpoint_id)` feeds one endpoint's results to it after the
runner has judged them. The first result whose verdict is `TARGET_DOWN` announces
one `TargetDown` event with `LIVENESS_PROBE_FAILED` and returns a `TARGET_DOWN`
truncation record naming that endpoint and counting what the batch put on the wire;
otherwise the run continues to the next endpoint. A probe that answers does not
stop these runs — the target is alive and a timeout on one endpoint is not a
finding. The verdict is always `LIVENESS_PROBE_FAILED`: neither runner has a
per-endpoint circuit breaker, so `CIRCUIT_BREAKERS_OPEN` cannot arise there (it
belongs to the stateful mode). An auth endpoint whose policy sends nothing leaves
the streak untouched.

**The cut is between endpoints, deliberately.** Both runners iterate endpoints
sequentially but dispatch each endpoint's batch concurrently, so a batch already
dispatched lands in full — walking every endpoint is what cost minutes, and
stopping at the first confirmed-down endpoint boundary is where the saving is.

**The shared monitor can abandon a probe in flight.** It runs the `HEAD` as a task
and races it against the cancellation token in poll-interval steps; on the mark it
cancels the task (a named `_abandon` step) and yields **no verdict**. Because the
race lives in the monitor, every mode that probes benefits — the replay and the
stateful watch just pass their token. `probe_liveness` keeps its boolean signature;
only the monitor's internal verdict widened to allow "no verdict". An abandoned
probe confirms nothing, so the run seals `cancelled` by itself.

**The post-loop cancellation seal is shared.** Both runners read the token only at
the *next* endpoint, so a cancellation landing while the last endpoint's batch was
in flight used to be lost and the run reported `completed`. The seal the stateless
loop already used (`seal_cancellation`) is now shared by both runners. A confirmed
dead target still outranks a cancellation, since it already stopped the run.

### Rejected

- **A shortened probe timeout** to fail faster on a dead target. It would
  manufacture a false dead-target verdict for a slow-but-alive target, turning a
  latency spike into an `aborted` run.
- **Cutting mid-batch.** A batch is one concurrent dispatch; stopping inside it
  would be a rewrite of the concurrent send path to save a fraction of one
  timeout, against a designed trade that already lands the in-flight batch in full.
- **An abandoned probe reporting a verdict.** Reporting "alive" would truncate the
  run with the wrong reason (`infrastructure_abort` rather than `cancelled`);
  reporting "dead" would manufacture a `target_down` verdict that then outranks the
  caller's own cancellation. An abandoned probe confirms nothing, so it yields no
  verdict and the run seals `cancelled`.
- **Duplicating the streak logic in each runner.** The monitor already expresses "a
  streak of target failures, then one probe"; a hand-rolled copy in each runner
  would be two more implementations to keep in step with the stateless fold, the
  replay and the stateful watch, and the first to drift. `TargetWatch` composes the
  one monitor instead.

### Consequences

Against a dead target the resilience and auth runners now cut at the first
confirmed-down endpoint boundary: re-measured on the same nineteen-endpoint
scenario, 14.6 s over 15 requests at one endpoint, `aborted` with `target_down` and
one `TargetDown` event, down from 230.4 s over 285 requests across all nineteen
and `completed`. A cancellation landing during the last endpoint's batch now seals
`cancelled` instead of being lost, and no run holds for a probe once cancelled. The
shared monitor now serves the replay, the stateful mode and the two sequential
runners from one implementation. One boundary remains, by design: a target whose
base URL answers while every endpoint is broken is still walked in full, because
any answered result resets the streak.

---

## ADR-086 — Every dispatched endpoint gets one stats row, in every mode { #adr-086 }

**Status:** accepted · `runtime/facade.py`, `runtime/findings/stats.py`

### Context

A runner records stats for the endpoints it sent requests to. An endpoint the
facade dispatched but the run never reached — a stateful chain that never got
there, a pass cut short — would have no row in
`RunStats.by_endpoint`. A reader of the run could not tell "this endpoint was not
part of the run" from "it was part of the run and nothing was sent", and every
consumer downstream (the report, the stored rows) would have to rebuild that
distinction from an input it no longer holds.

### Decision

**The facade seeds the missing rows, once, for every mode.** After the runner
returns, `run` passes the result through `seed_dispatched_rows`, which adds an
empty `EndpointStats` for every probed endpoint the runner left without a row and
leaves every existing row untouched. The seeding happens before
`record_safety_partition` folds in the endpoints the safety guard held back, so a
held endpoint keeps its own row with its `held_back_by`, and a seeded row is
always a dispatched one.

### Rejected

- **Each runner seeding its own rows.** One place per execution mode to forget
  the rule, and a new mode would ship without it unless its author knew.
- **The persistence layer inventing the missing rows.** The store would then
  create producer data it never received, and an engine result read outside the
  store would still be incomplete.

### Consequences

`stats.by_endpoint` covers every dispatched endpoint in every mode, so a
zero-request row is a measured fact rather than a gap. The store keeps one stats
row per run and endpoint (`UNIQUE (run_id, analysis_endpoint_id)`). A row can
still exist for an endpoint the run was never given — one only a stateful
transition reached — and the core records it with the
[`reached_by_transition`](../../core/protocol/vocabularies.md#coverage)
disposition.

---

## ADR-089 — The stateful shrink is budgeted, skips Hypothesis's explain phase, and the engine minimizes the sequence by replaying recorded requests { #adr-089 }

**Status:** accepted · Superseded in part by [ADR-207](runners.md#adr-207) · `constants.py`, `runtime/harness/settings.py`, `runtime/fuzzers/stateful/minimizer.py`, `runtime/fuzzers/stateful/resend.py`, `runtime/fuzzers/stateful/collector.py`, `runtime/fuzzers/stateful/outcome.py`, `runtime/fuzzers/stateful/violation.py`, `runtime/fuzzers/stateful/supervisor.py`

### Context

Left to Hypothesis with its default phases, reducing a stateful finding against a
real target costs far more than the exploration that found the defect. Measured on
a RealWorld API, one finding takes 50 to 80 seconds and 6 000 to 10 000 shrink
requests, for three separate reasons.

- Hypothesis's **`explain` phase** re-runs the whole machine against the target
  hundreds of times per finding, about 87 % of the shrink's cost, only to annotate
  the failure report Hypothesis prints. The engine never reads that report.
- Hypothesis's **shrink** reduces the failing step's payload well (a path
  parameter down to a single `"/"`, with live bundles and the target's real state
  behind it), but in no measured run does it shorten the **step sequence**. It
  minimizes its own choice sequence, not the engine's steps, and can even settle on
  a sequence longer than the first one that failed. The reported sequences carry
  six to ten steps where one is needed.
- Nothing **bounds** the shrink. Its cost depends on how long Hypothesis keeps
  exploring after its last improvement — measured at several hundred requests of
  tail that change nothing.

### Decision

**The machine runs the `explicit`, `generate` and `shrink` phases only, and so does the stateless shrink search (`shrink_settings`).**
`stateful_settings` sets them, derived from the exploration phases plus `shrink`.
Dropping `explain` changes no finding.

**Hypothesis keeps the payload shrink, under a request budget.**
`STATEFUL_SHRINK_REQUEST_BUDGET` (1 000) caps the wire requests one pass's shrink
may spend. The collector counts shrink re-sends per pass and keeps the pass's
**witness**: the best failure seen, ranked by the canonical size of the violating
step's payload and then by sequence length, a violation over a link error. Once
the budget is spent and a witness exists, the next send raises
`ShrinkBudgetSpentError` before the wire. Hypothesis may end such a pass through
its own determinism check instead of through that signal, so the collector's
record decides the verdict: `honor_budget_cut` keeps a verified `Reported` or a
`LinkBroken` and turns any other ending of a cut pass into
`ShrinkCutShort(witness)`, a sibling of `PassOutcome` under `MachineOutcome`.

**The engine minimizes the sequence by replaying recorded requests.** After a pass,
`settle_outcome` runs the sequence minimizer, under the same budget again: a
backward data slice over bundle values (a producer a kept step consumed stays; a
transition probe keeps its trigger), then greedy deletion of the remaining steps
to a fixed point. Each candidate is verified by `WireResender`, which re-sends the
recorded requests verbatim through the same gate and ledger as the rules — the
engine's record-and-replay model of reproducibility. A replay reproduces when it
answers with the same status and the violation's `recheck` reports the same
invariant under the same rule id. A `ShrinkCutShort` witness is re-sent once to
verify it before it is minimized; one that does not reproduce is `Flaky`.

`SHRINK_REQUEST_BUDGET` (500) stays the stateless shrink's budget. A stateless
attempt is one request; a stateful attempt re-sends a whole sequence, so the
stateful budget is its own, larger constant.

### Rejected

- **Dropping Hypothesis's shrink entirely.** It is what minimizes the payload, with
  bundle values injected and the target in the state the sequence built.
  Re-implementing that for a stateful step means pinning every injected field and
  replaying the prefix before each candidate.
- **Budgeting Hypothesis's shrink alone.** That bounds the cost but leaves the
  sequence as long as Hypothesis found it, padded with steps the defect does not
  need.
- **A time budget.** Elapsed time depends on the target's latency, so the same run
  would shrink differently on a slower day. A request budget is deterministic and is
  measured by the counter that already exists, `requests_shrink`.
- **Deleting steps freely, without the data slice.** A verbatim re-send carries the
  original ids, and the resources the original run created still exist on the
  target. Deleting the step that created a resource, or the request that triggers a
  transition probe, would still "reproduce", and the report would show a sequence
  that is not the defect.
- **Patching Hypothesis's module-level shrink limits.** Mutating a library's global
  constants from the engine is hidden, process-wide state that a Hypothesis upgrade
  can silently change.

### Consequences

On the same RealWorld target, a finding costs at most 1 000 shrink requests plus a
verifying re-send and finishes in a few seconds, an order of magnitude below the
default phases, and its `transition_sequence` holds only the steps the violation needs. The
reported reproducer is always one that reproduced on the wire: a deletion that
breaks reproduction is undone, and a budget-cut finding is either verified or
flaky, never reported unverified and never lost. The wire format does not change.
`CrashReport.minimal_payload` is the smallest payload the shrink reached within its
budget, not an absolute minimum. `StatefulViolationError` carries `recheck`, and
`ExecutedStep` records the `BundleBinding`s it consumed and produced, so the
minimizer judges and slices from the sequence alone. Reproduction is judged against
the target as the run left it, the same definition replay mode uses.

---

## ADR-102 — The auth run degrades per endpoint, and fails only when it crossed nothing { #adr-102 }

**Status:** accepted · Superseded in part by [ADR-212](runners.md#adr-212), [ADR-213](../../core/adr/core.md#adr-213) · Supersedes in part [ADR-050](#adr-050), [ADR-053](#adr-053), [ADR-058](#adr-058) · `exceptions.py`, `models/runtime/stats.py`, `runtime/runners/auth/runner.py`, `runtime/runners/auth/crossing.py`, `runtime/runners/auth/planners.py`, `runtime/runners/auth/chain.py`, `runtime/runners/auth/provisioning.py`, `runtime/runners/auth/producer_watch.py`, `runtime/runners/auth/constants.py`

### Context

An auth run crosses many endpoints, and each one brings its own precondition: an
owner resource the run has to create, sometimes through other resources the
creating endpoint consumes, or a role some declared identity has to hold. Against
a real API one of them is routinely out of reach — the only producer of a
resource is held back by the safety guard, a creation endpoint refuses the
payload it is sent, the producers of two bundles consume each other, or the
identity file spells no holder for a role.

Stopping the whole run on the first such endpoint discards the evidence every
other endpoint would have produced, and the user fixes one cause per run.
Skipping the endpoint silently is worse: the report would count a gap as
coverage.

### Decision

**Every access precondition is judged per endpoint.** A precondition the run
cannot meet leaves that endpoint unprobed with a typed `UnprobedReason` in its
`EndpointStats` row — `owner_producer_missing`, `owner_chain_cyclic`,
`owner_resource_unprovisioned` or `required_role_unheld`, beside the by-design
`declared_public` and `access_undeclared` — and the run moves on to the next
endpoint.

**Owner resources are provisioned once per bundle per run, through their chain.**
`plan_bundle_chain` orders the producers a bundle needs, dependencies first,
trying each candidate producer until one closes; a chain that comes back on
itself in every candidate is `owner_chain_cyclic`, and a bundle nothing produces
is `owner_producer_missing`. `OwnerResourceRegistry` provisions each link under
the owner, stores the value for every later consumer and remembers a failure so
no other consumer re-sends it. A bundle gets up to `PROVISIONING_ATTEMPTS` (5)
distinct payloads, drawn from a seed fresh for each run, the simplest one last; a
producer whose qualifying response lacks its declared field ends the attempts at
once. A crossing that yields a finding evicts the bundles it used, and the next
consumer provisions them again from a new draw. `ProducerWatch` records every
producer result and feeds the run-wide `TargetWatch`, so provisioning stops on a
dead target or a cancellation like the crossings do.

**Two conditions fail the run.** No valid identity is declared
(`AccessIdentityError`, before the first request): nothing can be crossed
anywhere. And, after the walk, the run had access policies to cross and crossed
none of them (`AccessUncrossableError`, carrying each such endpoint and its
reason). A run cut short by cancellation or a dead target does not raise it.

### Rejected

- **Failing fast on each precondition, one exception per cause.** One
  misconfigured endpoint hides the evidence of all the others, and an API with
  one unreachable producer could never be audited without editing its contracts.
- **A single provisioning attempt with the minimal payload.** A creation endpoint
  that refuses one payload — a duplicate value, a value a business rule rejects —
  often accepts another.
- **A fixed provisioning seed.** Every run, and every re-provisioning within one,
  would send the same payloads, and a target that refused them once refuses them
  again.
- **A per-consumer owner resource.** It multiplies the producer requests by the
  number of consumers and fills the target with resources no crossing needs.

### Consequences

A report shows which endpoints were crossed and, for every other targeted
endpoint, why it was not, so a gap is never read as coverage. The run fails only
when it produced no access evidence at all. Provisioning costs at most
`PROVISIONING_ATTEMPTS` producer requests per bundle per round, and those
requests are counted and recorded in the trace like any other. The auth runner
raises two exceptions, `AccessIdentityError` and `AccessUncrossableError`.

---

## ADR-103 — Findings redact the built-in sensitive names whatever the contract declares, and erase the credentials a request sent by value { #adr-103 }

**Status:** accepted · Supersedes in part [ADR-060](#adr-060) · Superseded in part by [ADR-109](#adr-109), [ADR-152](findings.md#adr-152) · `runtime/findings/redaction/sanitize.py`, `runtime/findings/constants.py`, `runtime/findings/materializer.py`, `runtime/findings/grouper.py`

### Context

Redaction by field name covers a credential that sits under a credential-bearing
name. Two cases escape it. A contract that declares no `sensitive_fields` —
nothing obliges a contract to declare them — would leave a `password` in the
request payload a report keeps. And a target does not always echo a credential
under such a name: an error page quotes the `Authorization` header it rejected, a
5xx dumps the request it failed on, a field called `detail` carries the session
cookie. Name matching cannot see those, and a text body also feeds the finding's
signature, so the credential would reach the signature as well.

### Decision

**The built-in names apply to the request payload whatever the contract
declares.** `sanitize_payload` always redacts `SENSITIVE_BODY_FIELDS`; the
contract's `sensitive_fields` add to that list, never replace it.

**The credentials a request actually sent are erased by value.**
`credential_values_of` takes the values of the credential headers the request
carried — the identity's headers and `ExecutionConfig.headers`, as merged for
that request — and `scrub_credential_values` replaces every occurrence with `***`
in each string of `minimal_payload` and `response_body`, at any depth. Each value
contributes its derived forms: the token after the scheme, each cookie's value,
the decoded `user:password` of a Basic credential and its password, and every
form with `/` written `\/` as a JSON encoder may write it. Forms are matched
longest first, and a form shorter than `MIN_SECRET_LENGTH` (8) is skipped.

**The signature is taken from the scrubbed text.** A text response body is
scrubbed the same way before it is fingerprinted, so a signature never carries a
credential.

### Rejected

- **Trusting the contract's declaration alone.** The declaration is input, and a
  missing one would turn into a leaked password; the built-in list costs nothing
  when the contract already names the field.
- **Matching the raw header value only.** A target echoes the bare token, the
  decoded Basic pair or a JSON-escaped form far more often than the full
  `Bearer …` header line.
- **Erasing values of any length.** A short credential value is a common
  substring, and erasing it would mangle the very body a report exists to show.
- **Recognizing secrets by shape.** The same reasons as in
  [ADR-060](#adr-060): it misses unexpected formats and erases innocent values.

### Consequences

A credential the run sent does not leave the engine in a finding, even when the
target echoes it in free text under an unrelated name. A credential shorter than
`MIN_SECRET_LENGTH` echoed outside a sensitive name stays visible; the trace is
untouched, because replay re-sends it byte for byte.

---

## ADR-104 — A broken business rule outranks the status, content-type and schema checks { #adr-104 }

**Status:** accepted · Supersedes in part [ADR-048](#adr-048) · Superseded in part by [ADR-137](#adr-137) · `runtime/oracles/precedence.py`, `runtime/oracles/registry.py`, `models/runtime/results.py`

### Context

The oracle order decides which violation a finding leads with, and a terminal
verdict stops the chain. `semantic_property` sat at `SEMANTIC` (55), after three
terminal checks: `status_code` (30), `content_type` (40) and `schema` (50). An input
that broke a declared business rule and also got back a 2xx whose status, content
type or body missed the declared response was reported as that deviation. The
chain stopped before the rule was evaluated, so the finding cited an intrinsic
rule ("the body matches the declared schema") and the rule the contract's author
stated never appeared.

The business rule is the most specific signal the engine has about a response: it
names what the call promised. A body that drifts from its schema is real, but it is
secondary when a stated rule is broken on the same response.

### Decision

**`SEMANTIC` moves to 30, right after `ACCESS_CONTROL` (25).** `STATUS_CODE` moves
to 35; `CONTENT_TYPE` (40), `SCHEMA` (50) and `LATENCY` (60) keep their values. The
full order is infrastructure, resilience, server error, access control, semantic
property, status code, content type, schema, latency.

The semantic verdict is non-terminal, so the oracles after it still judge the same
response and their violations join the same raw finding. `primary_violation` is the
first violation reported, so the response yields **one** finding whose primary
violation is the business rule, cited by its id, with any status, content-type or
schema deviation carried as a secondary violation.

### Rejected

- **Making the schema oracle non-terminal and reporting both.** One request would
  produce two findings for one case, each counted, grouped and shrunk on its own.
- **Moving the rule above the schema only.** On a 2xx the status-code and
  content-type checks are terminal too, so an undeclared success status or a wrong
  `Content-Type` would still hide the rule.

### Consequences

A finding that broke a declared rule cites that rule whatever else is wrong with
the response, and its signature carries the rule's id. The semantic oracle still
speaks only on a 2xx, so a non-2xx response is judged exactly as before. Access
control still comes first: a caller who should not have obtained the response at all
is the primary violation, ahead of any rule it also broke.

---

## ADR-105 — A connection the server drops is a crash in every mode, and drops alone never abort a live target { #adr-105 }

**Status:** accepted · Supersedes in part [ADR-052](#adr-052), [ADR-059](#adr-059) · Superseded in part by [ADR-132](#adr-132) · `runtime/http/error_classifier.py`, `models/runtime/execution.py`, `runtime/oracles/builtin.py`, `runtime/http/target_failure_streak.py`, `runtime/http/liveness.py`, `runtime/fuzzers/stateless/folding.py`, `runtime/fuzzers/stateful/circuit_breaker.py`

### Context

When a server process dies while handling a request, the client sees the
connection close without a complete response: httpx raises `RemoteProtocolError`,
`ReadError` or `WriteError`. Only the raw-socket chaos transport told that apart
from an unreachable target. On the httpx path the three exceptions fell to the
default `availability` category, which the infrastructure oracle suppresses. A
payload that crashed the server was recorded as "target unreachable", counted
toward the abort streak, and after five of them the endpoint was cut
`infrastructure_abort`. The most serious defect an API can have read as a network
problem, and the run looked clean.

### Decision

**The three exceptions classify as `connection_dropped`.** The category stays
outside `INFRA_CATEGORIES`, so it is never suppressed.

**The server-error oracle reports a drop as it reports a 5xx.** A dropped
connection raises `not_a_server_error`, with status code `0` (no response), in
every mode. Under a chaos request the resilience oracle judges it instead (see
[ADR-108](#adr-108) for the attacks that tolerate it).

**Drops count toward the target-failure streak.** `connection_dropped` joins
`TARGET_FAILURE_CATEGORIES` beside `timeout` and `availability`, so the abort
streak and the liveness probe still see a target that drops everything because it
is going down.

**A streak made only of drops, with a target that answers the probe, keeps
exploring.** The streak records how many of its failures were drops. When it trips
and the `HEAD` probe answers, a drops-only streak is an endpoint crashing on every
request, not an outage: there is no `infrastructure_abort`, and from then on that
streak counts a drop as an answer. The rule is the same wherever a streak is
watched: the stateless fold, the shared `TargetLivenessMonitor` (replay, the
stateful run-wide watch, the sequential runners' `TargetWatch`) and the stateful
per-endpoint circuit breaker, which does not open on drops alone. A probe that
fails still ends the run `target_down`, and a streak that mixes drops with
timeouts or refused connections aborts as before.

### Rejected

- **Keeping drops as infrastructure.** It hides the crash behind the suppression
  that exists for an unreachable target.
- **Taking drops out of the streak.** A target that is dying would drop every
  connection and never be probed, and the run would walk every endpoint against it.
- **Aborting on a drops-only streak.** The endpoint is cut at the moment it proved
  it crashes, and the evidence the rest of its budget would add is lost.

### Consequences

A crash mid-response is a finding wherever a response is judged, not only under
chaos, and a replay marks a re-sent request that drops as a violation. Each drop that advances a streak still
announces an `infra_failure` event. `by_category` counts drops under
`connection_dropped`, and a finding for one has status code `0`.

---

## ADR-106 — The identity tells two findings apart only for access control { #adr-106 }

**Status:** accepted · `models/runtime/crash_report.py`, `models/runtime/findings.py`, `runtime/findings/grouper.py`, `runtime/findings/deduplicator.py`; core `services/compare/`

### Context

A run with several identities splits each phase's budget across them. A defect
that does not depend on the caller (a 5xx on a malformed body, a schema
deviation) is then found once per identity. The finding signature and the dedupe
key both carried the identity label, so the same defect became three findings,
three crashes and three "unique" defects. Comparing two runs matched defects by
identity too, so a defect found under `alice` in one run and under `bob` in the
next read as one resolved and one new.

For access control the identity is the defect: `alice` reading `bob`'s resource
and `carol` reading it are two different crossings.

### Decision

**One predicate decides when the identity is part of a finding's key.**
`IDENTITY_SCOPED_INVARIANTS` holds `access_control`, and
`keyed_identity(invariant, identity_label)` returns the label for an invariant in
that set and `None` otherwise. `FindingSignature` compares and hashes through it,
and so does `ReportKey`, the dedupe key. Two findings that differ only in identity
are one defect unless their invariant is identity-scoped.

**A finding keeps the identity it was observed under.** The label is not erased:
the signature still carries it, the group is shrunk under the identity of the
finding that stands for it, and the crash report, the stored row and a replay all
name that identity.

**Comparing runs asks the engine.** The facade exports `keyed_identity`, and the
core's run comparison pairs defects through it. When the engine is not installed
the comparison is refused with `DEPENDENCY_UNAVAILABLE` naming it, rather than
guessing the rule.

### Rejected

- **Dropping the identity from every key.** It would merge distinct access-control
  crossings into one finding.
- **Keeping it in every key.** It multiplies one defect by the number of identities
  and inflates the unique count the run is judged by.
- **Restating the rule in the core.** Two copies could drift, and the comparison
  would pair defects differently from how the run deduplicated them.

### Consequences

The unique count of a multi-identity run counts defects, not defect-identity pairs.
A non-access-control crash shows one identity, the one it was first observed under.
The stateful suppression key ([ADR-065](#adr-065)) keeps its identity axis: a
sequence runs under one identity throughout, and reports are deduplicated with the
rule above afterwards.

---

## ADR-107 — Confirmed counts reconcile per endpoint and globally in every mode { #adr-107 }

**Status:** accepted · `runtime/findings/stats.py`, `runtime/findings/request_breakdown.py`, `models/runtime/stats.py`; storage `models/run.py`

### Context

The modes that never shrink (`performance`, `resilience`, `auth`) set the run's
`findings_confirmed` to `0` while their endpoints listed defects. Every stats
builder filled the per-endpoint `findings_confirmed` with the endpoint's unique
count, so even in `stateless` the rows did not add up to the run total, which was
counted before deduplication. A reader comparing the summary with the endpoint
table saw two different numbers for the same thing.

### Decision

**The run total and the endpoint rows come from the same counter.** Each builder
counts per endpoint and takes the run total as the sum:

| Mode | `findings_confirmed` counts |
| --- | --- |
| `stateless` | crash reports the shrinker reproduced, before deduplication |
| `stateful` | confirmed sequence reports |
| `performance`, `resilience`, `auth` | unique reports: a defect observed once is confirmed, since these modes have no reconfirmation step |

`findings_raw` is built the same way. In every mode the endpoint rows sum to the
run's total.

### Rejected

- **Keeping `0` to mean "not reconfirmed".** Next to a list of crashes it reads as
  "nothing found".
- **A separate "observed" counter.** It would change the report and protocol shape
  for a meaning the mode already makes clear.

### Consequences

In a mode without shrinking, `findings_confirmed` equals `findings_unique`. The
report, the stored metrics and the endpoint rows agree, and the document's shape is
unchanged.

---

## ADR-108 — Resilience judges the endpoint unattacked first, and sends the battery as a real caller { #adr-108 }

**Status:** accepted · Supersedes in part [ADR-052](#adr-052) · Superseded in part by [ADR-169](runners.md#adr-169) · `runtime/runners/resilience/runner.py`, `runtime/runners/resilience/identity.py`, `runtime/runners/resilience/raw_headers.py`, `runtime/runners/resilience/raw_attacks.py`, `runtime/runners/resilience/raw_socket.py`, `runtime/runners/resilience/attack.py`, `models/runtime/chaos.py`, `runtime/oracles/resilience.py`

### Context

A resilience finding says "this attack degraded this endpoint". Four things made
that claim unreliable:

- The battery went out anonymous, and the raw-socket attacks carried only `Host`.
  A protected endpoint answered `401` to every attack, so the mode measured the
  authentication layer, not the handler.
- An endpoint that already failed without any attack had its 5xx blamed on
  whichever attack hit it. An endpoint that answered `500` to everything produced
  one degradation per attack.
- Every dropped connection was a degradation. A server that closes the connection
  on an oversized body, a body that trickles in, or a request cut off mid-flight is
  defending itself. And a request cut inside its request line can get back a bare
  error with no status line, which read as a crash.
- The duplicate-keys body went out without `Content-Length`, so the server never
  read it as a body.

### Decision

**The battery is sent under the identity the endpoint's access demands.** A
`role_only` endpoint uses the first valid identity holding its required role; any
other endpoint, or a role no identity holds, uses the first valid identity; with no
valid identity the battery is anonymous. Raw-socket attacks carry the headers httpx
would send: `Host` (from the base URL without its userinfo), the Basic
`Authorization` httpx derives from URL userinfo, and the base request's own
headers, then the attack's lines, which win. Headers that frame the message or
steer the exchange (`Host`, `Content-Length`, `Transfer-Encoding`, `Expect`,
`Connection`, `Keep-Alive`, `Proxy-Connection`, `TE`, `Trailer`, `Upgrade`) are
decided by the attack only.

**A clean base request goes first, once per endpoint, and is judged on its own.**
It is sent through the ordinary path and judged contract-free like any request
outside chaos. A 5xx or a dropped connection is a `not_a_server_error` finding on
the base request, whose reproducer is the base payload. When the base request
fails, the battery still runs and is recorded, but no attack is blamed. When it
succeeds, the attack verdicts stand.

**Each attack declares whether a drop is a rejection.** `ChaosAttack.expectation`
is a `ChaosExpectation`; `slow_partial_body`, `oversized_body` and
`closed_mid_request` set `drop_is_rejection`, and every other attack keeps the
default, under which a drop degrades. On the raw socket, a first line that is not
an HTTP/1.x status line is a drop, so only the cut-request attack tolerates a
statusless reply. A worker that writes a traceback to the socket and closes is a
crash.

**The duplicate-keys body is framed** with its `Content-Length`. A base URL whose
port cannot be parsed is refused by the raw transport as an unsendable request
instead of failing the run.

### Rejected

- **Re-sending the clean request after a 5xx to confirm it.** An attack that leaves
  the endpoint broken for good would make the re-send fail as well, and the
  degradation would be excused: a false green. The clean request has to be the
  reference taken before any attack.
- **An anonymous battery.** It tests the authentication middleware on every
  protected endpoint.
- **Every drop is a degradation.** It penalizes a server for refusing a request it
  should refuse.
- **A statusless reply is always a rejection.** A crashing worker that writes
  anything but a status line would pass.

### Consequences

A resilience run sends one more request per endpoint, counted and traced like the
others. An endpoint that fails on everything is reported once, on its base request,
instead of being muted or blamed on every attack. The base request keeps its path
parameters as placeholders, so an `owner_only` endpoint is attacked under its
owner's identity on the placeholder path.

---

## ADR-109 — An echoed credential is matched in any per-character encoding a server writes { #adr-109 }

**Status:** accepted · Supersedes in part [ADR-103](#adr-103) · Superseded in part by [ADR-123](#adr-123) · `runtime/findings/redaction/sanitize.py`, `runtime/findings/redaction/credential_forms.py`, `runtime/findings/redaction/echo_patterns.py`, `runtime/findings/constants.py`, `runtime/trace/url_userinfo.py`

### Context

The value pass of [ADR-103](#adr-103) matched each credential form literally, plus
one variant with `/` written `\/`. Servers encode echoed text per character, and
encoders differ: Go's `encoding/json` writes `<`, `>` and `&` as `<`,
`>`, `&`; Jackson writes non-ASCII as `é` in upper-case hex; an HTML
error page writes `&#38;`, `&#x26;` or `&amp;`; and one encoder may escape some
characters of a string and leave others raw. A credential echoed in any of those
forms stayed in the finding.

The credential in the base URL's userinfo was not among the values scrubbed at
all. httpx turns `user:pass@` into a Basic `Authorization` header, and a server that
echoes the header or the password left it in the clear. With an empty password
(`user:@` or `user@`) the username is the secret.

### Decision

**Each form is matched character by character.** A character other than an ASCII
letter or digit may appear raw or in any of its encodings: a JSON short escape, a
`\uXXXX` escape in either case (a surrogate pair beyond the BMP), a decimal or hex
numeric entity, or any HTML5 named entity for it. Encodings may mix within one
echo.

**Two spellings, matched separately.** Inside a JSON string a backslash only opens
an escape; in plain text a backslash is itself, and `\/` is still accepted. Each
spelling reads a text one way only, so a near miss never backtracks through
alternative splits.

**The URL userinfo is a sent credential.** Its forms are the Basic header httpx
sends and that header's forms, and the secret: the password decoded and as written
(with its percent-escapes in upper and lower hex), or the username when there is no
password.

**`MIN_SECRET_LENGTH` (8) applies to the form itself.** A form shorter than that is
not scrubbed in any encoding.

### Rejected

- **A list of whole-string escapers, one per known encoder.** Encoders mix forms
  within one string, so whole-string variants miss the mixtures real servers write.
- **One pattern that accepts JSON escapes and raw backslashes together.** On a near
  miss it backtracks exponentially.
- **Decoding the body and matching the decoded text.** The report shows the text the
  server sent; replacing inside a decoded copy would change it.

### Consequences

A credential echoed by a Go, Java or HTML error page is scrubbed. Some echoes are
still not matched: a value encoded twice, the URL-safe base64 of a token, a header
credential reflected percent-encoded, an echo split across lines, and a credential
used as an object key (keys are never rewritten). The trace is untouched, as before.

---

## ADR-110 — A route veto reads a path as every modelled server chain does { #adr-110 }

**Status:** accepted · `runtime/http/route_reading.py`, `runtime/http/route.py`, `runtime/safety_guard/`

### Context

The safety guard vetoes a route as a pattern: it reduces every path to the route a
server would dispatch it to and compares those shapes. It read each path two ways,
decoded once and decoded twice, dropping path parameters after decoding. Real
server chains apply the same steps in different orders. A servlet container may
drop `;` parameters before decoding, so `%3B` stays literal, or decode first, so
an encoded `;` starts parameters. Some split on backslashes before dropping
parameters. A proxy in front may decode once, or normalize dot segments, before
the container sees the path. A path such as
`users;v=1%2F{id}/x//%2e%2e/notify//%2e%2e` reaches a vetoed route under one of
those orders while both readings the guard computed miss it.

### Decision

**Each reading is a named server pipeline.** `SERVER_PIPELINES` lists nine chains,
each named for the server, or the proxy and server, it stands for, and each a
sequence of steps: drop path parameters, decode once (with or without `;`), the
first of two decodings, split on backslashes, and normalize dots as a proxy does.
Every pipeline ends with what a router does last: split on backslashes, then
resolve dot segments. Each pipeline runs with and without merging repeated slashes
first, so a path has at most 18 readings, and it is covered when any of them
matches a veto. The guard fails closed.

### Rejected

- **Keeping the decode-once and decode-twice pair.** It misses every order that
  drops parameters or normalizes dots before decoding.
- **Every permutation of the steps.** It models no real server, holds routes no
  server would dispatch to, and grows with each step added. A named row can be
  checked against the server it stands for.

### Consequences

A path the run declares, a follow-up and a recorded row are all judged by the same
readings. The cases the guard does not foresee are unchanged: a value filled in at
run time, a non-canonical declared path, and a server that decodes more than
twice.

---

## ADR-116 — A request poisons one field, and its intent travels to the oracles, the trace and the replay { #adr-116 }

**Status:** accepted · Supersedes in part [ADR-033](#adr-033) · Superseded in part by [ADR-173](models.md#adr-173), [ADR-174](compiler.md#adr-174) · `models/runtime/intent.py`, `models/runtime/draw.py`, `strategy_compiler/zone.py`, `strategy_compiler/body.py`, `runtime/fuzzers/phases.py`, `runtime/payload.py`, `runtime/http/injector.py`, `runtime/oracles/context.py`, `runtime/trace/`

### Context

A boundary or invalid request whose fields are all drawn from the phase's builder
at once says nothing about which field a rejection was for, and an acceptance
cannot be pinned on any of them. An oracle that reports "the API accepted an
invalid value" needs to know which value was meant to be invalid, and so does a
reader of the finding. The shrink reconstructs a pass's strategy from the compiled
parts, so whatever marks the poisoned field must be compiled into the strategy,
not added on the side when a pass is planned.

### Decision

**One poisoned field per request, always.** In a poisoning phase each zone
compiles a `one_of` of variants, one per field the phase can poison: that field
from the phase's poison, every other one valid. The request draws one poisonable
zone in that variant and every other zone valid. A phase no zone can poison has no
strategy for the endpoint and is not planned.

**A zone draws a `ZoneDraw`.** `ZoneDraw(values, poisoned_field)` is what every
zone strategy draws, in every phase; `poisoned_field` is `None` outside a poisoned
variant. A body that is not an object is the field `BODY_ROOT` (`"$"`), and a body
left out of a draw is `NO_BODY_DRAWN`.

**`RequestIntent` is the value the request carries.** `RequestIntent(phase,
poisoned_zone, poisoned_field)` is frozen, and the zone and the field are set
together or not at all. `ZonedPayload.from_mapping` reads it off the draws (two
poisoned zones raise), `with_field` keeps it, the injector copies it to
`RequestBlueprint.intent` (`phase` is a derived property for the readers that need
nothing else), and `ResponseContext.intent` exposes it to the oracles.

**The trace records it as three facts.** A `TracedRequest` keeps `phase`,
`poisoned_zone` and `poisoned_field` as flat fields with no default, and its
`intent` property reconstructs the value, so a replay sends the request with the
intent it was drawn with.

**The report keeps its shape.** `bare_values` unwraps the draws where a finding
is materialized, so `minimal_payload` is the values a request sent, keyed by zone.

### Rejected

- **Poisoning in the pass planner.** The shrink reconstructs the strategy from the
  compiled parts and would never see it.
- **A marker key inside the drawn values.** A reserved key is fragile and leaks to
  the wire.
- **Two poisoned fields when aggressiveness is high.** Two fields make the
  attribution ambiguous again. `aggressiveness` belongs to the attack phase.

### Consequences

Every boundary and invalid request names the one field it is about. The oracles
and the reserved-header rule read the intent, never the phase
([ADR-118](#adr-118), [ADR-119](#adr-119)). A trace carries two more fields per
request.

---

## ADR-118 — A success that accepts the poisoned field outside its declared schema is an `input_validation` finding, one per field { #adr-118 }

**Status:** accepted · Superseded in part by [ADR-137](#adr-137), [ADR-176](findings.md#adr-176), [ADR-177](findings.md#adr-177) · `runtime/oracles/input_validation.py`, `runtime/oracles/precedence.py`, `runtime/oracles/builtin.py`, `runtime/oracles/schema_check.py`, `models/runtime/crash_report.py`

### Context

An API that answers 2xx to a value its own spec declares invalid is not
validating its input: the defect a schema-driven fuzzer is best placed to find.
Reading it off the phase ("a 2xx in the invalid phase is a finding") is wrong both
ways. An invalid draw can fall back to a valid value when the field has no
candidate on its wire, and a boundary draw can be invalid (`max + 1`, `""` below
`minLength`).

### Decision

**`InputValidationOracle` judges the field the intent names.** It runs on a 2xx
whose intent names a poisoned field with a declared schema. It reads the value the
request sent, by zone:

| Zone | Value judged |
|---|---|
| `path`, `query` | the value drawn, as sent |
| `header` | the header's text, matched without case |
| `body` | the field of the body, or the whole body for `$`; for a form or multipart body, the text the encoder sent |

A field the request did not send is absent, which is not `null`. An absent field
breaks the schema only when it is required. A sent value is read on a text wire as
the declared type through the strict literals ([ADR-117](compiler.md#adr-117)) and
checked by `validate_value`.

**It is non-terminal, between the business rule and the status.** Its precedence
`INPUT_VALIDATION` (33) runs after `SEMANTIC` (30) and before `STATUS_CODE` (35).
A business rule still leads a finding that breaks one ([ADR-104](#adr-104)), and a
response that also misses its declared status carries both violations.

**The accepted field is the rule.** The verdict carries `ViolatedRule(id=
"<zone>.<field>")`, such as `query.limit` or `body.$`, and `input_validation`
belongs to `DECLARED_RULE_INVARIANTS`. Findings group by rule id, so a run reports
one finding per endpoint and field.

**A declared numeric format bounds the value.** `validate_value` holds a field
declared `int32`, `int64` or `float` to its word. An unformatted integer is
unbounded there: the `int64` the valid phase draws from is a choice of generation,
not a promise of the spec ([ADR-113](compiler.md#adr-113)). The rule reaches the
response schema oracle too, on purpose.

### Rejected

- **Judging by phase.** An invalid draw that is in fact valid would be reported,
  and an invalid boundary draw would not.
- **An intrinsic rule with a fixed id.** It cannot name the field, and grouping
  by rule id would fold every field of an endpoint into one finding.

### Consequences

The built-in oracles are ten. A lenient API gets one finding for each field it
fails to validate, each naming the field. The core labels the rule as the declared
schema it is ([ADR-125](../../core/adr/core.md#adr-125)).

---

## ADR-119 — Credential headers belong to the identities and `Content-Type` to the transport { #adr-119 }

**Status:** accepted · `runtime/http/reserved_headers.py`, `runtime/http/credentials.py`, `runtime/http/injector.py`, `runtime/trace/rehydrate.py`, `runtime/fuzzers/stateful/`

### Context

A spec that declares `Authorization` as a header parameter makes it a field the
generator draws. Laid over the credentials, a generated value replaces the
identity's token, and the request is sent as nobody while the run believes it
spoke for an identity. A generated or configured `Content-Type` replaces the one
that describes the body actually sent, so the server parses the body as something
else.

### Decision

**Reserved names are the credentials' and the transport's.** `reserved_for(config
headers, identity)` is the lowercased names of the credential headers (the config
and the identity merged) plus `Content-Type`.

**A generated header with a reserved name is dropped, unless it is the poisoned
field.** When the intent poisons that header, the generated value goes out and the
intent says so. The rule reads the intent, not the phase.

| Header | Order, lowest first |
|---|---|
| a credential | config → identity → the generated value, only when it is the poisoned field |
| `Content-Type` | the encoded body's, replacing a config one → the generated value, only when it is the poisoned field; multipart leaves it to the client, which writes the boundary |

**The identity stays the identity.** A dropped generated header does not unlabel
the request; only an admitted, poisoned header that shadows one of the identity's
own drops its label.

**A replay applies the same rule to the credentials.** A traced header with a
reserved name is dropped, and every dropped name is refilled from the live
credentials. The traced `Content-Type` is kept: it is the one that went out, and a
replay has no compiled endpoint to recompute it.

**A state link cannot write into a reserved header.** A rule step or a transition
probe that would is a `StatefulLinkError`, so the run stops with `state_link_abort`
rather than dropping the write and reporting it consumed.

### Rejected

- **Filtering the reserved headers out in the core's projection.** The engine
  could then never poison them.
- **Dropping a state-link write silently.** The step's `consumed` bindings would
  claim a value the request never carried.

### Consequences

Every request speaks for the identity it was built under, and a body goes out with
the media type it was encoded for. The credential and content-type headers are
still attacked, one at a time, as the poisoned field.

---

## ADR-120 — An endpoint whose exploration raises is isolated as `engine_failure`, and the run goes on { #adr-120 }

**Status:** accepted · Superseded in part by [ADR-133](#adr-133) · `runtime/bulkhead.py`, `log.py`, `exceptions.py`, `models/runtime/results.py`, `models/runtime/run_status.py`, `models/runtime/trace.py`, `runtime/runners/loop.py`, `runtime/runners/auth/`, `runtime/runners/resilience/runner.py`, `runtime/fuzzers/stateful/outcome.py`, `runtime/fuzzers/stateful/supervisor.py`, `runtime/fuzzers/stateless/`, `runtime/harness/settled.py`; core `adapters/stdio/engine_log.py`

### Context

A defect of the engine (an exception while generating, building or folding one
endpoint's requests) propagates out of the run. The run ends with no result: no
findings for the endpoints already explored, no report, nothing that says which
endpoint broke or why.

### Decision

**A bulkhead around each endpoint.** `guard_endpoint(endpoint_id, work,
evidence=...)` wraps one endpoint's work in the shared loop (stateless and
performance), in auth and in resilience. The control exceptions pass through
untouched: `StopExplorationError`, `asyncio.CancelledError` and
`SafetyGuardBreachError`, which must still stop the run; `KeyboardInterrupt` and
`SystemExit` are not `Exception`s and are never caught. Any other exception becomes
an `EngineFailure`.

**The failure is a cut of that endpoint.** Its `TruncationRecord` has reason
`ENGINE_FAILURE`, the endpoint id, the requests it sent and a `detail` of
`<type> @ <file>:<line>` of the root cause, exception groups unwrapped. The run
explores the other endpoints, and `run_status_of` ends it `truncated`, never
`completed`. `kept_cut` folds the cuts: one that halts the run outranks any other,
and otherwise the first recorded stands.

**What the endpoint sent is kept.** `SentEvidence(results, findings)` is what the
endpoint had sent and found when it raised. The shared loop reads it through the
required `EndpointLoopSpec.evidence_of` (the stateless fuzzer's `sent_to`); auth
and resilience record each result before judging it. Concurrent sends are gathered
with `gather_settled`, so every sibling's result is recorded before the first error
is raised again.

**The message and traceback go to the engine's logger.** `engine_failure_record`
logs the error with its traceback on `ENGINE_LOGGER_NAME` (`specforge_engine`).
The library adds no handler; the embedding process decides where the records go,
and the core writes them to stderr while it serves the protocol on stdout.

**The other shapes fail the same way.** A stateful pass that raises anything the
outcome table does not classify ends as `MachineFailed`, and the supervisor records
an `ENGINE_FAILURE` cut owned by the endpoint whose rule raised (the first endpoint
otherwise) and keeps the results. A raised stateless pass re-raises the same error
when Hypothesis replays it, so the detail names the engine's error, not
Hypothesis's wrapper. When shrinking raises, every finding group is reported
unverified and the run is cut `engine_failure` at the endpoint being shrunk.

**An auth endpoint with no valid request is not a defect.** It is cut
`generation_exhausted` with the detail `no valid request available to cross`: the
endpoint's own strategy produced no candidate, and the run goes on.

### Rejected

- **Catching per phase inside an endpoint.** A broken phase would go on spending
  on the others without saying why.
- **The exception message in `detail`.** It can echo drawn values or a credential,
  and the detail travels to the report and the database. Type and location say
  where to look; the log says the rest.

### Consequences

One defective endpoint costs that endpoint, never the run. A run with an engine
failure is `truncated` with the failing endpoint named. A replay re-sends a trace
and explores no endpoint, so it has no bulkhead.

---

## ADR-123 — Credential redaction covers one encoding layer per character over the whole echo { #adr-123 }

**Status:** accepted · Supersedes in part [ADR-109](#adr-109) · `runtime/findings/redaction/sanitize.py`, `runtime/findings/redaction/credential_forms.py`, `runtime/findings/constants.py`, `models/base_url.py`

### Context

[ADR-109](#adr-109) matches each credential form per character in any encoding a
server writes, and leaves some echoes unmatched: the URL-safe base64 of a Basic
token, a header credential echoed percent-encoded, a credential used as an object
key, and the same secret in another Unicode normal form. Beyond those lie a value
encoded twice and an echo split across lines. Chasing every one has no end.

### Decision

**The scope is one encoding layer per character, over the whole echo.** Inside it,
every form is matched:

- a Basic token padded and unpadded, in the standard and the URL-safe base64
  alphabets;
- every form percent-escaped, in either hex case, header credentials included;
- every form in NFC and NFD;
- object keys, scrubbed like values.

`MIN_SECRET_LENGTH` (8) still applies to each form.

**Outside it, nothing is pursued.** A server that encodes a secret twice, or
splits it across lines, returns a text no client shows as the secret; matching it
needs the backtracking [ADR-109](#adr-109) rejects.

**The userinfo stays where it can be found.** A base URL whose fragment holds an
`@` is refused at the boundary, with a message to percent-encode any userinfo: a
URL split by hand would read the fragment as userinfo and miss the real one.

### Rejected

- **Dropping a body that looks like it holds a credential.** It removes the
  evidence of real findings on a heuristic.
- **Decoding layers until nothing changes.** It needs the backtracking that
  [ADR-109](#adr-109) rejects, for echoes no client shows as the secret.

### Consequences

Every echo inside the scope is scrubbed in the finding; the trace is not redacted
([ADR-060](#adr-060)). A double encoding and a split echo stay in the clear: that is
the stated limit.

---

## ADR-130 — The payload family travels in the request intent { #adr-130 }

**Status:** accepted · Extends [ADR-116](#adr-116) · `models/runtime/draw.py`, `models/runtime/intent.py`, `models/runtime/trace.py`, `runtime/payload.py`, `runtime/trace/recorder.py`, `runtime/trace/rehydrate.py`, `strategy_compiler/zone.py`, `strategy_compiler/body.py`

### Context

An oracle that judges an attack needs to know what the poisoned value was meant to
do: an unescaped echo matters for a script or an injection payload, not for an
oversized integer. The value alone does not say it, and guessing the family from
the value's text would duplicate the pools the compiler drew it from. The family
is known only where the candidate is drawn ([ADR-126](compiler.md#adr-126)), and
the runtime does not import the compiler.

### Decision

**The family rides the same channel as the poisoned field.**
`ZoneDraw.attack_family` is set by the zone or body compiler from the drawn
`PoisonCandidate`, and `ZonedPayload` copies it into `RequestIntent.attack_family`
beside `poisoned_zone` and `poisoned_field`. Both values reject a family without a
poisoned field. The type is the kernel's `AttackFamily`, which the models
re-export, so the runtime reads it with no edge to the compiler.

**The trace records it as `poisoned_family`, with a default.** A valid draw, a
`boundary` or `invalid` draw and an untagged attack payload carry no family, so
`None` is a legitimate value. `poisoned_family` is the one `TracedRequest` field
with a default, so a trace written without it still loads. The `intent` property
rebuilds the full value, and a replay is judged with the family it was drawn with.

### Rejected

- **Inferring the family from the payload text.** A second classifier of what the
  pools already label.
- **A side table keyed by the drawn value.** Two pools may share a spelling, and
  the shrink would have to keep the table aligned with its draws.

### Consequences

An oracle gates on `context.intent.attack_family`, never on the phase. A payload
without a family is never judged by an oracle that requires one.

---

## ADR-131 — Five security oracles judge a named signal anchored on the intent { #adr-131 }

**Status:** accepted · `runtime/oracles/security/`, `runtime/oracles/precedence.py`, `runtime/oracles/builtin.py`, `runtime/oracles/rules.py`, `runtime/oracles/sent_value.py`, `runtime/oracles/response_walk.py`, `runtime/http/error_classifier.py`, `shared/sensitive_names.py`, `models/runtime/crash_report.py`

### Context

An attack pass that draws real payloads finds nothing unless a response is judged
for what an attack provokes: a leaked internal, an exposed secret, a reflected
payload, a privileged key the server took, a request it could not finish. A signal
read off the phase alone would report every attack request; a signal read off the
response alone cannot tell the payload's effect from the API's normal output.
Each check must also state where it stops seeing.

### Decision

**Five oracles in `runtime/oracles/security/`, each anchored on the intent.** They
speak only on a request whose intent names a poisoned field. Each cites a declared
rule: the poisoned field as `<zone>.<field>`, built by `rules.declared_field_rule`,
or the exposed key as `response.<key>`. Findings group by rule id, so a run
reports one finding per endpoint and field.

| Oracle | Precedence | Signal | Stated limit |
|---|---|---|---|
| `input_induced_timeout` | 5, terminal | a `timeout` on a poisoned request | a read timeout only; a pool, write or connect timeout is `availability` |
| `mass_assignment` | 28 | a 2xx echoes an undeclared body key with the value sent | a key taken silently is not observable; confirmed by a control ([ADR-138](#adr-138)) |
| `information_disclosure` | 31 | a leak marker in a non-2xx body, outside the echo of the sent value | a 5xx stops the chain at `server_error`, so in practice it reads 3xx and 4xx |
| `sensitive_data_exposure` | 32 | a secret-looking key on a 2xx, by name, that the response schema does not declare | values are never read |
| `reflected_payload` | 34 | an active payload echoed unescaped | an HTML response and the reflectable families only ([ADR-135](#adr-135)) |

**Placement.** The four response oracles are non-terminal between `SERVER_ERROR`
(20) and `STATUS_CODE` (35), so a crash still leads and a status deviation is
judged beside them. `input_induced_timeout` runs at 5, ahead of the infrastructure
suppressor (10), which keeps every other timeout silent ([ADR-132](#adr-132)).

**Shared pieces.** `sent_value` reads what the request sent for a field by zone,
`response_walk` walks the nested objects and texts of a body, and
`shared/sensitive_names` is the name predicate the finding redaction uses too.

### Rejected

- **Judging by phase.** Every attack response would be a finding.
- **Reading the values of response keys for secrets.** A value pattern misfires on
  hashes and ids; a name is what the schema can be checked against.

### Consequences

The built-in oracles are fifteen. The five invariants belong to
`DECLARED_RULE_INVARIANTS`, and the core labels and ranks them
([ADR-139](../../core/adr/core.md#adr-139)).

---

## ADR-132 — The oracle pipeline is the only infrastructure suppressor, and the streak counts judged failures { #adr-132 }

**Status:** accepted · Supersedes in part [ADR-105](#adr-105) · `runtime/fuzzers/stateless/folding.py`, `runtime/oracles/builtin.py`, `runtime/http/target_failure_streak.py`, `runtime/http/liveness.py`, `runtime/fuzzers/stateful/circuit_breaker.py`, `models/runtime/execution.py`

### Context

A fold that skips the oracles for a result in `INFRA_CATEGORIES` never lets a
timeout reach `input_induced_timeout` ([ADR-131](#adr-131)). A streak that spares
only dropped connections from an `infrastructure_abort` ([ADR-105](#adr-105)) cuts
an endpoint that hangs on every attack payload as an outage, at the moment it
proved the defect.

### Decision

**Every result goes through the pipeline.** The stateless fold judges each result,
and `InfraOracle` is the one place where an unanswered request is silenced. The
streak observes the folded result, so it sees what the pipeline concluded.

**The streak counts judged failures.** `ExecutionResult.is_judged_failure` is a
result an oracle turned into a finding, or a dropped connection, which is judged
by definition. When a streak trips and the liveness probe answers, a streak made
only of judged failures is an endpoint failing in a way the engine reports: the
streak calls `count_judged_as_answers()` and exploration goes on. A failed probe
still ends the run `target_down`; a streak with one unjudged failure aborts. The
rule holds in the stateless fold, the `TargetLivenessMonitor` and the stateful
circuit breaker.

### Rejected

- **A second suppression in the fold.** Two places decide what is silent, and the
  pipeline's order stops meaning anything for the categories the fold drops.
- **Exempting timeouts from the streak.** A dying target would never be probed.

### Consequences

A poisoned request that times out is a finding, and the endpoint keeps its budget.
A timeout on a request with no poisoned field stays suppressed.

---

## ADR-133 — The shrink is bulkheaded per endpoint { #adr-133 }

**Status:** accepted · Supersedes in part [ADR-120](#adr-120) · `runtime/runners/stateless.py`, `runtime/runners/loop.py`, `models/runtime/results.py`, `runtime/bulkhead.py`

### Context

A shrink that raises and leaves every finding group of the run unverified
([ADR-120](#adr-120)) lets one defect on one endpoint's finding discard the
confirmation of every other endpoint.

### Decision

**Each shrink runs inside `isolate`, keyed by its endpoint.** An exception records
an `engine_failure` cut for that endpoint, with the wire requests its attempt
spent, and leaves its finding unattempted. The other findings of that endpoint are
not attempted; the findings of every other endpoint are shrunk as usual.

**The cut is reported where it belongs.** `ShrinkOutcome.engine_failures` carries
the cuts in the order they were raised. The shared loop puts each one on its
endpoint's stats row, unless the exploration already cut that row, and offers the
first one as the run's cut, so the run ends `truncated`.

### Rejected

- **Catching per finding and moving on within the endpoint.** The same defect
  would raise again on each finding of the endpoint, spending requests to learn
  nothing.

### Consequences

A shrink defect costs the confirmation of one endpoint, never the run. The outer
isolation of the resolve step stays for a failure outside any single shrink.

---

## ADR-135 — A reflected payload is judged only in an HTML response { #adr-135 }

**Status:** accepted · `runtime/oracles/security/reflected_payload.py`, `models/media_type.py`

### Context

APIs echo what they were sent: a validation error quotes the bad value, a created
resource returns its fields. In a JSON body that echo is data, not markup, and
nothing executes it. Judging every echo of an active payload would report the
normal behaviour of most APIs as a vulnerability.

### Decision

**`reflected_payload` judges a response whose media type renders as markup.** It
reads `text/html` and `application/xhtml+xml`, by the media type's essence. It runs
only for the families that are dangerous when reflected verbatim (`xss`,
`injection`, `sql_injection`), and only when the sent value carries a metacharacter
that changes what a page does until it is escaped. The limit is a record of its
own, not only a row of [ADR-131](#adr-131), because it is the one a reader is most
tempted to lift.

### Rejected

- **Every content type.** The finding would fire on each JSON error message.
- **Every family.** A reflected path or an oversized number is not an injection.

### Consequences

An echo in a JSON body is never this finding. A JSON API whose front end renders
it without escaping is out of the oracle's view: the engine does not see the page.

---

## ADR-137 — One raw finding per violated rule { #adr-137 }

**Status:** accepted · Supersedes in part [ADR-104](#adr-104), [ADR-118](#adr-118) · `runtime/fuzzers/stateless/folding.py`, `runtime/fuzzers/stateful/violation.py`, `runtime/fuzzers/stateful/rule.py`, `models/runtime/stats.py`

### Context

A response judged by non-terminal oracles can break several rules: an accepted
invalid field and an undeclared status, a leak and a business rule. One raw
finding with a primary violation and secondaries is grouped and shrunk by its
primary, so the other rules are never counted, confirmed or reported on their own.

### Decision

**The stateless fold records one `RawFinding` per rule.** `folding._record_finding`
keeps the first violation of each `(invariant, rule_id)`, in the pipeline's order,
and records a finding carrying that violation alone. Each one is grouped, shrunk
and confirmed by itself.

**The stateful machine raises the first violation not yet reported.**
`first_new_violation` skips the violations whose signature an earlier pass
reported, so a step that broke two rules reports the second on a later pass
instead of being suppressed behind the first.

### Rejected

- **Keeping secondary violations on one finding.** The report would show a rule
  that was never confirmed on its own.

### Consequences

`findings_raw` counts a response that breaks two rules twice. A response that
breaks a business rule and misses its declared status yields two findings, each
leading with its own rule.

---

## ADR-138 — An intent-anchored finding is confirmed against a control request { #adr-138 }

**Status:** accepted · Superseded in part by [ADR-151](findings.md#adr-151) · `runtime/fuzzers/stateless/control_checks.py`, `runtime/fuzzers/stateless/shrinking.py`, `runtime/harness/minimal.py`

### Context

Two security signals can be the endpoint's normal behaviour rather than the
payload's effect. A server may echo a key such as a role whatever the request
sent, and an endpoint may time out on every request. A minimal payload that
reproduces either signal still does not show that the poisoned field caused it.

### Decision

**After the minimal payload reproduces, a control request is sent.**
`CONTROL_CHECKS` maps an invariant to a `ControlCheck`: how to build the control
payload from the `Reproduction`, and whether the control's response shows the same
signal. For `mass_assignment` the control leaves the poisoned key out and looks for
the same echo; for `input_induced_timeout` it gives the poisoned field its minimal
valid value and looks for a timeout. A control that shows the signal refutes the
finding.

**A refuted finding counts as flaky.** It did not hold when re-examined, and no
closer name exists in the findings vocabulary; it stays flaky until a taxonomy
gives a refuted finding its own name.

### Rejected

- **A control for every invariant.** The other signals are not normal behaviour by
  construction, and each control costs a request.

### Consequences

A confirmed `mass_assignment` or `input_induced_timeout` finding names a cause the
control ruled in. Each control is one more shrink request. The stateful mode sends
no controls.

---

## ADR-142 — What a pass leaves unspent goes to the next pass of the same identity, up to its own share { #adr-142 }

**Status:** accepted · `runtime/fuzzers/stateless/carry_over.py`, `runtime/fuzzers/stateless/fuzzer.py`, `runtime/fuzzers/stateless/exploration.py`, `models/runtime/stats.py`

### Context

A phase's share is planned before any request: `plan_passes` gives each `(phase,
identity)` pass its slice of the budget. A pass can spend less. Hypothesis ends a
test silently when it has exhausted a strategy's choices, so a `boundary` pass over
a three-value enum runs three examples of a quota of fifty without raising
anything. Measured at the default budget, `boundary` realizes 45 % of its plan on
the lab target and 51 % on the RealWorld Go target, and `invalid` 47 % on the Go
target. What a pass did not spend was lost.

### Decision

**A `CarryOverLedger` per exploration keeps each identity's unspent examples.**
It belongs to one call of `StatelessFuzzer.fuzz`; nothing is global.

- Before a pass runs, `fund` raises its share by what its identity left pending,
  **at most its own planned share**, so no pass runs more than twice its plan.
  What exceeds that stays pending for the identity's next pass.
- After the pass, `settle` keeps pending what the funded pass did not run.
  `explore_pass` returns a `PassOutcome(exhausted, examples_run)`, and
  `examples_run` counts the payloads Hypothesis handed over, sendable or not: an
  unsendable request still spent its example.
- A pass skipped because its phase was exhausted for another identity hands its
  whole share to its identity's pending count (`skip`).
- Passes run in phase order, so the remainder only moves forward. `valid` is first
  and never receives. A pass with `fill_budget` (a concurrency-ladder step)
  repeats payloads until full and never leaves a remainder.

**The budget each phase got is a value object.** `ledger.budget_by_phase` maps each
planned phase to `PhaseBudget(planned, carried_in)`, summed across identities, and
travels on `ExplorationOutcome.budget_by_phase` to the endpoint's stats
([ADR-144](#adr-144)). What a phase left unspent is not stored; a reader derives it
from `planned + carried_in` and the requests `by_phase` counts. Whatever is still
pending after the last pass is unspent, and stays visible that way.

### Rejected

- **Re-planning the passes when a phase runs out.** More code for the same
  effect, and the plan stops being a pure function of the endpoint.
- **Counting the results the fold kept, or the requests sent.** The first couples
  the count to what folding chooses to keep; the second misses an unsendable
  request that did spend its example.
- **Giving the remainder to the next pass of any identity.** It would cross the
  quotas `share_budget` kept apart on purpose.
- **No cap.** An empty `boundary` would double `invalid` and change the split
  [ADR-141](measurement.md#adr-141) measured.

### Consequences

`examples_planned` and the progress total do not move: carry-over only moves a
remainder, so the examples a run sends never exceed what it planned. A short phase
now funds the next phase of the same caller instead of ending the endpoint early.
A ledger that settles more examples than it funded is a bug and fails an
assertion.

---

## ADR-143 — A 400 or 422 to a request that conforms to its contract is a `contract_completeness` finding { #adr-143 }

**Status:** accepted · Superseded in part by [ADR-176](findings.md#adr-176) · `runtime/oracles/contract_completeness.py`, `runtime/oracles/sent_value.py`, `runtime/oracles/semantic/input_constraints.py`, `shared/schema_check.py`, `runtime/oracles/precedence.py`, `models/runtime/crash_report.py`, `models/runtime/engine_input.py`

### Context

On the RealWorld Go target, 13 to 15 % of the `valid` phase's requests were
answered 400 or 422. The engine sent what the OpenAPI document declares; the
server enforced rules the document does not declare, such as an email format the
validator requires on a field declared `string`. Read as noise, those answers hide
a real defect of the API: its contract is incomplete, so no client can know what
the server accepts.

### Decision

**A new invariant, `contract_completeness`,** with the declared rule "a request the
contract accepts must not be rejected as invalid". It names the property that must
hold, like the other hygiene invariants (`status_code_conformance`,
`content_type_conformance`, `response_schema_conformance`).

**It is judged only when the request provably conforms.** The oracle speaks on a
response that is all of:

- a 400 or 422 (401, 403 and 404 are about credentials, access and unknown ids,
  which other oracles own);
- to a request that was sent, with no poisoned field in its intent;
- at an endpoint that declares response contracts (a replay, a transition probe
  and a resilience base request are judged without one, and stay silent).

The request must then conform, field by field and zone by zone, to what was
declared, in the strict reading `sent_in_declared_shape` gives:

| What is checked | How |
| --- | --- |
| type, range, length, `enum`, required | `validate_value`, on the value as the server reads it from its wire |
| `pattern` | matched anywhere in the text, as JSON Schema does; a pattern that does not compile never matches |
| `format` | checked by a format checker that covers the common formats (`email`, `date-time`, `uri`, `hostname`, …); a format it cannot evaluate means conformance cannot be shown, and the oracle stays silent; `password` and `binary` are presentation hints and restrict nothing |
| `uniqueItems`, `minProperties`, `maxProperties` | checked at any depth |
| input constraints | the request must not decidedly break one the endpoint declares (the semantic phase sends such requests without poisoning a field) |
| credentials | when the declared access policy is anything but `public`, the request must carry a credential: an identity or a configured auth header |

Anything not shown to conform makes the oracle return `CONTINUE`. It judges the
request, never the phase it was drawn in.

**The rule names a field only when the response names it as a message.** The
oracle walks the response body's nested objects. It skips the keys the rejection's
own declared response schema gives its envelope, and keeps the keys whose value
is a message: a string, or a list of strings. Each key, case-folded, is matched
against the leaf names of every declared request field at any depth. The first key
whose leaf belongs to **exactly one** declared field gives the rule id
`<zone>.<path>`, such as `body.user.email` for a body `{"errors": {"Email":
[…]}}`. Otherwise the rule id is `request`. The rule's label in the report is
"Incomplete contract".

**It runs before `status_code_conformance` and is not terminal.** `OraclePrecedence`
places `CONTRACT_COMPLETENESS` (35) after `REFLECTED_PAYLOAD` (34) and before
`STATUS_CODE` (36), which is terminal and would end the chain on an undeclared
400. A 400 the contract does not declare, to a conforming request, yields two
findings, one per rule ([ADR-137](#adr-137)).

### Rejected

- **Attributing the field by the text of a message** (`"invalid email"`). Short
  field names such as `name` or `id` match prose by chance.
- **Trusting the phase** and judging every 4xx of `valid`. A bug in the generator
  would be reported as a defect of the API, which is a false finding.
- **Attributing by the shrink's delta** against the minimal payload. The shrink
  minimizes the payload, not the cause.
- **Naming it `undeclared_validation`.** It reads as a sibling of
  `input_validation` while meaning its opposite: one accepts what is invalid, the
  other rejects what is valid.
- **Citing the whole request as `*`.** It reads as a wildcard.

### Consequences

Measured without inferred contracts, the Go target yields 10 signatures, all from
`valid`, all but one attributed to a field: `body.user.email` on `POST /users` and
`POST /users/login`; email, image, password and username on `PUT /user`; body,
description and title on `POST /articles`; and `request` on `POST /articles`. With
inferred contracts the count drops to 3, because the model declares what the
validator enforces ([ADR-147](measurement.md#adr-147)). The three left are 422s
`{"errors": {"database": …}}`: uniqueness violations, a state conflict the server
answers as a validation error, which name no field and cite `request`. The lab
target yields one, on `GET /search`, where a valid search term with a quote is
rejected: the same root cause as its `information_disclosure` finding, reported
under both rules. The Go target's signature count also stops varying between
repetitions.

A rejection body whose envelope the response contract declares under a field's
name (an `errors.body` key) cites `request`, and so does one that names the field
only inside a location list. An optional body left out while it declares a
required field counts as not conforming, and the oracle stays silent. The report
ranks the invariant last, below `content_type_conformance`, and `explain_finding`
explains it with a fixed template.

---

## ADR-144 — Each endpoint reports its requests, raw findings, attack families and budget by phase { #adr-144 }

**Status:** accepted · `models/runtime/stats.py`, `runtime/findings/request_breakdown.py`, `runtime/findings/stats.py`, `runtime/runners/loop.py`, `runtime/runners/performance/ladder.py`, `strategy_compiler/fields/attack/numeric_families.py`; storage `migrations/0004_endpoint_phase_breakdown.sql`; core `services/persistence/phase_breakdown.py`

### Context

How a run's budget was planned and spent, phase by phase and endpoint by endpoint,
was visible only to an external measurement. The run's `by_phase` totals say which
phases sent requests, but not at which endpoint, nor whether a phase got what it
was planned, nor which attack families the `attack` phase exercised.

### Decision

**`EndpointStats` gains four maps,** filled where the counting already happens:

| Field | Counts | Empty when |
| --- | --- | --- |
| `by_phase` | the endpoint's requests per phase; they sum to `requests` | nothing was sent |
| `findings_by_phase` | the endpoint's raw findings per phase of the traffic that produced them; a load step's `latency_degradation` counts under `valid`, so it is not bounded by `by_phase` | the mode observes no raw findings (`stateful`, `replay`) |
| `by_attack_family` | requests whose intent names an attack family, per family | no request carried a family |
| `budget_by_phase` | each planned phase's `PhaseBudget(planned, carried_in)` ([ADR-142](#adr-142)) | the mode does not plan by phase |

Two passes of one endpoint add up, and a ladder's steps merge into one budget.

**Numeric attack payloads carry their family**, so `by_attack_family` counts them.
An integer or number payload is tagged `business_logic` when it is a small
magnitude (sign, zero, off by one) or an edge of the declared range, and
`resource_abuse` from the 8-bit signed maximum (`WORD_OVERFLOW_MAGNITUDE`, 127) up,
word-size overflow. A value both families claim takes `business_logic`, and only a
family the request asked for is used.

**The report carries them.** The report document is `schema_version` 1.20,
additive over 1.19: each `endpoints[]` entry, and each endpoint of `get_run`,
carries the four maps, `{}` when there is nothing to count, as `by_category` is.
The protocol version does not move. Storage adds the four columns in migration
`0004`, as nullable JSON text: an empty map is stored as `NULL` and read back as
`{}`, and a row written before the migration reads `NULL`.

### Rejected

- **Three parallel maps** (`planned_by_phase`, `carried_by_phase`,
  `unspent_by_phase`). Three structures to keep aligned for one concept; the value
  object keeps planned and received together, and the unspent part is derived.
- **Recording only what was carried over.** It cannot answer planned against
  realized per phase and endpoint, which is the question the numbers exist for.
- **Tagging every numeric payload with the type's first family.** It would call
  an overflow probe a business-logic probe.

### Consequences

A reader of a stored run sees where each endpoint's budget went without any tool
but the report. The measurement in [ADR-141](measurement.md#adr-141) can be
repeated from report documents alone. A database at version 3 migrates to 4 when
it opens; nothing is rewritten.

---

## ADR-145 — A load step has a fixed size, is judged against the latency its concurrency predicts, and is confirmed by measuring twice { #adr-145 }

**Status:** accepted · Supersedes in part [ADR-061](#adr-061) · `runtime/runners/performance/ladder.py`, `runtime/runners/performance/degradation.py`, `runtime/runners/performance/runner.py`, `runtime/runners/performance/constants.py`, `models/runtime/stats.py`

### Context

The concurrency ladder judged a step degraded when its p95 exceeded the baseline's
by more than the tolerance: with the default 0.5, more than 1.5 times. Measured on
the lab target, ten runs with the steps `[1, 4, 8, 16]`, an endpoint with no bug
(`/items`) was flagged degraded in **10 of 10** runs at 4, 8 and 16, with p95 of
1.4, 5.5, 12.5 and 27 ms. The server queues requests: with one worker, latency
grows linearly with the requests in flight, and that is not a degradation. The
false positive is deterministic, so measuring twice under the same rule would
confirm it twice. The planted quadratic endpoint (`/slow`) went 6.4, 67.5, 262.7
and 918 ms.

The step size also came from the endpoint's `valid` share of its split, so a
change to a profile's split, its risk weighting or a contract's own budget changed
how many samples a step measured.

### Decision

**A step sends a fixed number of samples.** `LADDER_STEP_SAMPLES` (120) times the
run's `load_factor`, rounded up to whole batches of `concurrency × identities`, so
each identity's share is whole batches. 120 leaves six samples in the nearest-rank
p95 tail. The size depends on nothing in the split, the risk or the contract. The
`valid` phase is compiled from the profile, not the split, so an endpoint whose
split funds no `valid` examples still has a baseline; `ConcurrencyLadderError`
remains for a step above `max_concurrency`.

**A step degrades against the latency its concurrency predicts.** With `c` the
step's concurrency and `c_base` the baseline's:

```
degraded  ⇔  p95 > p95_base × (c / c_base) × (1 + tolerance)
```

A server that queues linearly stays clean; a superlinear one does not.

**A degradation is confirmed by measuring twice, the baseline included.** If the
first round marks any step degraded, the runner measures the baseline and every
degraded step once more, with the same size and concurrency. A step stays
`degraded` only if it exceeds its baseline in both rounds, each round against its
own baseline. `LoadStepStats.remeasured` carries the second window (`None` for a
step measured once), and the `latency_degradation` finding is anchored on the
sent request at the second window's p95. The number of rounds is the constant
`DEGRADATION_CONFIRMATIONS` (1). A step the confirmation did not measure, because
the run was cancelled or the round was truncated, is not degraded: what was not
confirmed is not reported.

### Rejected

- **An absolute floor in milliseconds.** It depends on the machine and the
  target.
- **A statistical test between windows** (Mann-Whitney). Disproportionate
  machinery for a decision on one percentile.
- **Re-measuring only the degraded step.** A baseline that was anomalously fast
  stays the reference, and the noise it carries is not corrected.
- **A knob for the number of confirmations.** It is the engine's stability, not
  a user's policy.
- **Keeping the step size tied to the split.** A measurement's sample count
  would move whenever a budget decision moves.

### Consequences

On the same ten runs, `/items` is degraded in **0 of 10**, and `/slow` is degraded
and confirmed in **10 of 10** at 4, 8 and 16, its second window nearly identical
to the first. Under the predicted-latency rule alone, one `/items` run of ten
exceeds at 16 (26.8 times the baseline against an allowed 24); the confirmation
removes it. Confirmation costs one window more per degraded step plus one for the
baseline, and only when something degraded. Each step of a report's
`load_profile` carries `remeasured` (report 1.20); a run stored earlier reads it
`null`.

---

## ADR-185 — Path and header values are spelled in OpenAPI's `simple` style, each part as the query spells it { #adr-185 }

**Status:** accepted · `shared/wire/spelling.py`, `shared/wire/texts.py`, `runtime/http/route.py`, `runtime/http/injector.py`, `strategy_compiler/fields/default/alphabet.py`, `constants.py`

### Context

The query is written by the HTTP client: `true` and `false` in lowercase, an
array as one parameter per item. Python's own spelling of a path segment or a
header gives `True`, `/None`, `[1, 2]` for an array and the text of a `dict` for an
object, which no server reads as the value meant. An oracle that judges the value
as drawn while the wire carries another text judges a value the server never saw:
a false `input_validation` on a boolean path parameter, and a
`contract_completeness` silenced on every endpoint with a boolean in its path.

### Decision

**One spelling module.** `parameter_text` writes a scalar as the query does:
`true`, `false`, an empty text for `None`, `str` for the rest. `simple_parts` and
`simple_text` write a path or header value in OpenAPI's `simple` style: an array's
items, an object's keys each followed by its value, joined by commas, each part
spelled by `parameter_text`.

- **Path.** Each part is percent-encoded, a comma inside it included, and the
  commas between parts are sent as such (`path_segment`). An empty text (a `None`,
  an empty array, an empty object) is a segment URL normalization strips, so the
  request is unsendable.
- **Header.** The `simple` text, sent as one header (RFC 9110's list syntax).
- **Nulls.** A query, header or form field drawn `None` is not sent;
  `is_omitted_field` is the one rule, read by the injector and the oracles.

**The generator filters with the same spelling.** A drawn path segment or header
is checked as it will be written, so the generator, the injector and the oracle
see one text.

**Arrays and objects in a path or header are sent, not judged.** Their candidates
stay: a request that `input_validation` cannot read still reaches the server-error,
exposure and reflection oracles. The reader marks them unreadable
([ADR-177](findings.md#adr-177)), because an item can hold a comma, a framework may
not split the header, and RFC 9110 lets a server trim each element.

### Rejected

- **Python's spelling.** It is no server's spelling.
- **Dropping the generator's array and object candidates for paths and headers.**
  It loses the coverage of server errors and exposure, and prevents nothing false.
- **Reading a header array by splitting on commas.** An item with a comma is read
  wrong, and the finding is false.

### Consequences

The bytes on the wire change for path and header values that are not strings, and
match what an OpenAPI client sends. A boolean path parameter is judged as the
server received it, and a path value drawn `None` makes the request unsendable.

---

## ADR-196 — An unsafe method no producer judged is held as a write under load { #adr-196 }

**Status:** accepted · Supersedes in part [ADR-058](#adr-058): which endpoints `write_operation` holds · `runtime/safety_guard/policy.py`, `models/runtime/stats.py`, `models/runtime/labels.py`

### Context

The safety guard held an endpoint out of `performance` and `resilience` only when
a producer declared `write_operation`. Two kinds of endpoint reached those modes
with no such declaration: every endpoint of a run without a producer, and an
endpoint whose contract could not be produced or used, since a failed contract
declares nothing. The risk defaults read an omitted `write_operation` as `false`,
so a `POST`, `PUT` or `DELETE` nobody judged looked exactly like one a producer
had judged harmless, and received the mode's whole load against a live API.

### Decision

**An unjudged write on an unsafe method is held as `assumed_write`.** `RiskFlag`
gains `ASSUMED_WRITE`, raised when the endpoint has no declared risk, or a risk
whose `write_operation` is unset, and its method is not safe (`is_safe_method`:
anything but `GET`, `HEAD` and `OPTIONS`). It holds in the modes
`write_operation` holds in — `performance`, `resilience` and any custom mode —
and never in `stateless`, `stateful`, `auth` or `replay`. `allow_side_effects`
lifts it with the rest of the guard.

**`EndpointRisk` tells an unjudged write from a declared non-write.**
`write_operation` and `external_side_effects` default to `None`, not `false`.
Only a declared `write_operation` wins over the method: `false` sends the
endpoint, `true` holds it as `write_operation`. An unset `external_side_effects`
holds nothing: no method says an endpoint reaches past the API.

**A declared flag outranks an assumed one.** `assumed_write` comes last in
`RiskFlag`'s precedence, so a route vetoed by both names the declared flag. The
hold is reported like any other: `held_back_by` `assumed_write`, a new member of
`HoldReason`, and the run's signal names `withheld_by_safety_guard`.

### Rejected

- **Holding unjudged writes only when a contract failed.** It protects an
  inference run whose producer failed for an endpoint, and leaves every run
  without a producer — the most common load run — sending its whole battery to
  every write endpoint. The guard cannot tell why nobody judged an endpoint, and
  it does not need to: nobody did.
- **Trusting the risk defaults.** Reading an omitted `write_operation` as `false`
  turns a contract that is silent about writes into a declaration that the
  endpoint does not write. A partial `risk` section, or one the producer only
  half filled, is the case where the default does the most harm.

### Consequences

A `performance`, `resilience` or custom run without a producer, or with contracts
that leave `write_operation` out, now holds back every endpoint whose method is
not safe, and its signal comes out `degraded` with `withheld_by_safety_guard`.
Such a run measures only the safe endpoints until the operator either declares
`write_operation: false` where it is true (in a contract, or through a producer
that judges it) or passes `allow_side_effects`. The prompt asks the inference
producer to always state `write_operation`, so an inferred contract normally
judges it. `stateless`, `stateful` and `auth` runs are unchanged.

## ADR-223 — The liveness probe sends three spaced `HEAD`s before it calls a target down, and a silent known-good request falls back to it { #adr-223 }

**Status:** accepted · Refines [ADR-035](#adr-035), [ADR-066](#adr-066) · `runtime/http/constants.py`, `runtime/http/orchestrator.py`, `runtime/fuzzers/stateless/folding.py`

### Context

Every mode decides that a target is down through one question: does it still
answer? The probe asked it once. A single `HEAD` lost to a target that was
restarting a worker, pausing for a garbage collection or dropping one connection
ended the whole run `aborted` with `target_down`, and every finding it had not
confirmed yet became `unverified`. The stateless fold asked it even more
narrowly behind a streak of `5xx`: it re-sent the last known-good request once,
and a lost answer to that one request was enough to cut the run, without asking
the base URL at all.

### Decision

**The probe asks three times.** `probe_liveness()` sends up to
`LIVENESS_PROBE_ATTEMPTS` (3) `HEAD`s to the base URL and calls the target alive
at the first answer; any response counts, a `5xx` included. Between attempts it
sleeps the transport's exponential backoff with its own base,
`LIVENESS_PROBE_BACKOFF_BASE_S` (0.25 s), plus the usual jitter: 0.5 to 1.5 s, then
1 to 2 s. The sleep ends at once when the run is cancelled.

**A silent known-good request falls back to the probe.** Behind a streak of `5xx`
the stateless fold still re-sends the known-good request first, since an answer to
it proves the target serves real requests. When that request gets no answer, the
fold asks the probe, and cuts `TARGET_DOWN` only when the probe gets none either.

**The spacing is a constant of the transport.** It is not a run option: it does
not change what a run finds on a live target, only how sure the run is before it
gives up on a dead one, and every mode reads the same probe.

### Rejected

- **Retrying the probe with the run's retry policy.** That policy retries only
  some statuses and a connect timeout, and its backoff base is a run setting that
  can be zero; the probe needs a pause that holds whatever the run's settings are.
- **More attempts, or longer pauses.** Each attempt can wait a full request
  timeout against a target that hangs, so three attempts already cost up to three
  timeouts. A target that has not answered in that window is not coming back
  within the run.
- **Ending on the known-good request alone.** One lost answer is the case the
  probe exists to tell apart; ending on it skips the question.

### Consequences

A dead target is declared down a little later: within a few seconds when its
connections are refused, and within three request timeouts plus 1.5 to 3.5 s of
pauses when it hangs, about 33 s at the default 10 s timeout. A target that misses
one answer keeps its run, and the run keeps the findings it would otherwise have
left unverified. Neither the known-good request nor the `HEAD`s enter the trace or
the request totals.

## ADR-231 — A numeric string is compared and aggregated as a number, and two spellings of one amount leave equality undecided { #adr-231 }

**Status:** accepted · `runtime/oracles/semantic/evaluator.py`

### Context

Many APIs send an amount as a string (`"19.90"`), and a business rule compares it
or sums it: `total == sum(lines.amount)`, `max(lines.amount) <= limit`. Summed or
ordered as text, `"100.00"` sorts below `"9.00"` and a sum of strings is a
concatenation, so a correct total reads as a broken rule. Read as a float,
`"0.10"` plus `"0.20"` is not `"0.30"`. And two strings can spell one amount
differently: a server that stores `747.0` and answers `"747.00"` has not changed
the value, while a code such as `"007"` and `"7"` is not the same code.

### Decision

**A numeric string takes part as a `Decimal`.** A string that spells a finite
decimal number joins arithmetic, ordering, and the aggregations `sum`, `avg`,
`min` and `max` as an exact `Decimal`, beside plain numbers. An aggregation whose
items cannot all be read as numbers is undecided, never a finding.

**Two numeric strings of one value spelled differently leave `==` and `!=`
undecided.** The same spelling is equal, and two strings of different values are
unequal, as text would say; only the case where text and number disagree is left
open.

### Rejected

- **Floats.** Binary rounding makes exact money rules fail on correct servers.
- **Comparing every pair of numeric strings as numbers.** `"007"` and `"7"` would
  be equal, and a rule over codes or identifiers would pass a server that changed
  them.
- **Comparing them as text.** `"747.0"` against `"747.00"` would accuse a server of
  breaking an amount it kept.

### Consequences

Rules over amounts sent as strings are decided, and an exact total is equal to the
sum of its lines. A rule whose only disagreement is the spelling of one amount
says nothing rather than accuse the API; [rules the run could not
decide](../engine-internals.md#rules-the-run-could-not-decide) count it as
undecided.

---

## ADR-238 — A rule rounds a number exactly, and leaves a tie undecided { #adr-238 }

**Status:** accepted · Extends [ADR-231](#adr-231) · kernel `specforge_contracts/semantic.py`; `runtime/oracles/semantic/rounding.py`, `runtime/oracles/semantic/numeric.py`, `runtime/oracles/semantic/evaluator.py`

### Context

An API that charges tax, converts a currency or splits a payment rounds its result.
A rule that says "the total is the subtotal plus its tax" without the rounding is
broken by every correct answer that rounded; one written with a tolerance accepts
wrong answers near it. The rounding itself is ambiguous at one point: a value
exactly halfway between two results rounds up under half-up and to the even digit
under the banker's rule, and nothing in the code a model reads says which one the
server's library applies.

### Decision

**A node rounds.** `{"kind": "round", "value": <node>, "digits": n}` rounds a
number to `n` decimal places, `0` to `12`, `0` when omitted. The value is rounded
in decimal, from its written form, so `19.9` is `19.9`, never `19.899999...`.

**A tie is undetermined.** A value exactly halfway between two results is
undetermined, and so is a JSON float within one part in 10^12 of its size from a
tie, the noise binary arithmetic leaves. Away from a tie every round-to-nearest
mode gives the same result, and the rule is decided.

**Anything that is not a finite number is undetermined**, as any other arithmetic
on it is.

### Rejected

- **A tolerance on the comparison.** It accepts a wrong cent and has no right size
  across currencies and magnitudes.
- **Picking a rounding mode.** It would accuse every server that uses the other
  mode, on exactly the values a tie produces.
- **A `digits` past 12.** No business amount is kept past it, and a model asking for
  more is writing something else.

### Consequences

A rule can state an amount the way the code rounds it, and it is decided on every
value but a tie. A server that rounds a tie either way is never accused for it.

---

## ADR-239 — A rule subtracts two dates of one shape in days, and leaves equality between a container and a value undecided { #adr-239 }

**Status:** accepted · Extends [ADR-231](#adr-231) · `runtime/oracles/semantic/moments.py`, `runtime/oracles/semantic/evaluator.py`

### Context

Rules over dates are among the most common a handler sets up: a booking lasts at
most 30 nights, a loan's term is the days between two dates, a refund is allowed
within 14 days of the purchase. Dates travel as ISO 8601 text, and a rule needs a
way to measure the distance between two of them. A date and a date-time, or a local and a zoned date-time, also mean
different things: which day `2026-03-01` is depends on a zone the text does not
carry.

A model also writes equalities that compare a list or an object with a single
value (`items == 3` for a count, a field the response wraps in a list). Read
literally, a list is never equal to a number, so `!=` would hold and `==` would
break on every response: a finding on a healthy endpoint.

### Decision

**`-` between two dates gives days.** Two texts of the same shape subtract: two
dates (`YYYY-MM-DD`) give whole days, an integer; two date-times without a zone, or
two with one (`Z` or `±HH:MM`), give days as an exact decimal. A text matches a
shape only whole, and only when it names a real date.

**Two shapes are undetermined.** A date minus a date-time, or a zoned minus a local
date-time, is undetermined. The other operators read dates as text.

**A container against a value is undetermined.** `==` and `!=` between a list or
an object and a string, a number or a boolean are undetermined. Two containers,
and a container against `null`, compare as values.

### Rejected

- **A days node, or a date function per unit.** A difference in days covers nights,
  terms and windows; hours are a fraction of a day, and a new node would be one more
  kind for a model to misuse.
- **Taking a date as midnight UTC.** It decides, by assumption, a rule the server
  may compute in another zone.
- **Reading a list as its length, or its single element.** It guesses what the
  rule meant.

### Consequences

A rule can bound a span of time, and a model is told how. A comparison that cannot
mean what it says is never a finding; it counts among the rules the run could not
decide.
