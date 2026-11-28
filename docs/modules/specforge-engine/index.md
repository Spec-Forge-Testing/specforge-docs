# Spec Forge Engine

Spec Forge Engine is the fuzzing engine of the pipeline. Given a validated
description of an API's endpoints — the request zones and the per-value
generation contract of each field, the risk and attack hints, the expected
responses and the links between operations — it compiles that description into
Hypothesis `SearchStrategy`s and drives property-based HTTP runs against the
live API. It reports crashes, contract violations, latency-SLA breaches and
resilience degradations as typed, deduplicated findings, and records every
request it sent so a run can be reproduced.

> Its job is to answer one question: *"given everything we know about this
endpoint, what input makes it misbehave — and what is the smallest such input?"*

It is the last stage of the pipeline: `contract_assembly` supplies the endpoints,
`core_ast` and `semantic_inference` enrich them with business rules, risk and
attack hints, and `core/` hands the result to this engine and persists what
comes back.

```mermaid
flowchart LR
    A[/CompilerInput/] --> P["policy<br/><i>(validate)</i>"]
    P --> C["strategy_compiler<br/><i>(compile)</i>"]
    C --> B[("EngineInput")]
    B --> E["engine<br/><i>(execute · check · shrink · report)</i>"]
    T[/live API/] <--> E
    E --> R[("EngineRunResult")]
```

## Development and testing

The package targets Python 3.11+. Installation and verification commands are in
[Development & Testing](../../developer-guide/contributing.md#test-a-compose-module).
It depends on Hypothesis for generation, an async HTTP client for execution,
pydantic for the boundary DTOs, and the shared kernel
[`specforge_contracts`](../contracts/index.md) for the vocabularies it shares
with the rest of the pipeline.

## Quick start

`compile_strategies` and `run` are the two entry points:

```python
from specforge_engine import (
    BaseStrategyContract, CompilerInput, EndpointSpec, RequestZones,
    ExecutionConfig, ExecutionMode, Strategy,
    StatelessOptions, ReplayOptions,
    ConfirmedFinding,
    compile_strategies, run,
)

spec = EndpointSpec(
    method="GET",
    path_url="/notes/{id}",
    zones=RequestZones(path={"id": BaseStrategyContract(type="integer", minimum=1)}),
)

# 1. Compile the validated contract into an executable engine input.
outcome = compile_strategies(CompilerInput(endpoints=[spec], strategy=Strategy.DEFAULT))
for excluded in outcome.exclusions:
    print(excluded.method, excluded.path_url, excluded.reason)

# 2. Run against the live API in one of the six modes, tuned by that mode's options.
config = ExecutionConfig(base_url="http://localhost:8000")
result = run(
    outcome.engine_input,
    config,
    mode=ExecutionMode.STATELESS,
    options=StatelessOptions(),
)

for finding in result.findings:
    if isinstance(finding, ConfirmedFinding):
        report = finding.report
        print(report.method, report.endpoint, report.invariant_violated, report.minimal_payload)
print(result.status, result.stats.total_requests, result.stats.findings_unique)

# 3. Reproduce that run: re-send its recorded trace verbatim.
replay = run(
    outcome.engine_input,
    config,
    mode=ExecutionMode.REPLAY,
    options=ReplayOptions(trace=result.trace),
)
print(replay.fidelity.level, len(replay.fidelity.divergences))
```

`compile_strategies` returns a `CompilationOutcome`: the `EngineInput` plus one
`EndpointExclusion` per endpoint that could not be compiled — a rejected
endpoint is reported, never silently dropped. `run` returns an
`EngineRunResult`: the `findings` (a closed union of confirmed, flaky,
unverified and refuted outcomes), the terminal `status`, the `RunStats`, the
`ExecutionTrace` that reproduces the run, and a `ReplayFidelity` when the run
was itself a replay.

## The three stages

| Stage | Question it answers | Output |
|---|---|---|
| **1. policy** | Is this compiler input well-formed for the chosen strategy? | the same input, or a `PolicyError` |
| **2. strategy_compiler** | What values can each field take, per generation phase? | `CompilationOutcome` |
| **3. engine** | Which of those values breaks the API, and what is the smallest one? | `EngineRunResult` |

The policy stage does no HTTP and no LLM calls; the compiler does no HTTP and
never re-validates; the engine consumes `EngineInput` alone and never sees a
`Strategy`. Data flows one way through typed DTOs, so each stage is
testable in isolation. See [Architecture](architecture.md).

## Public API { #the-public-facade }

Everything you import comes from the top-level `specforge_engine` package;
internal module paths are an implementation detail. The surface is the two
entry points, the input DTOs the orchestrator builds, the output DTOs it
consumes, the per-mode `*Options`, the cancellation and progress types, the enums a
consumer touches, and the trace helpers. The full list is in the [API reference](api-reference.md).

`compile_strategies` is named so that it does not hide the builtin `compile`.
`run` takes a strict `ExecutionMode` — the mode selects a runner object from a
registry, never a branch.

## The six execution modes

| Mode | What it does |
|---|---|
| `STATELESS` | fuzz each endpoint independently, addressing resources by the values earlier responses returned; shrink each failure to a minimal reproducer |
| `STATEFUL` | drive sequences of linked operations as a state machine, pass after pass until it has sent its exploration floor and four in a row find nothing new; a consumer with no value sends its producer chain first; shrink the failing payload, then minimize the sequence, re-sent with the values its own producers return |
| `REPLAY` | re-send a recorded trace verbatim and report how faithfully the API behaved |
| `PERFORMANCE` | fuzz under a scaled load with a latency-SLA oracle active; report latency and crashes as observed, and shrink and control every finding judged against the contract as stateless does |
| `RESILIENCE` | send chaos-shaped requests (oversized, slow, malformed) built on a valid request, and confirm a degradation by resending its attack |
| `AUTH` | cross the declared identities against each endpoint's access policy; flag a 2xx a caller should not have obtained, report a crash as observed, and leave a finding judged against the contract unverified |

Each mode's sequence and the options it accepts are in
[Execution modes](execution-modes.md).

## Reproducibility

The engine is the one intentionally non-deterministic part of the pipeline.
Reproduction is by **record and replay**, not by seed: a run records the
ordered trace of the requests it actually sent, and `REPLAY` mode re-sends that
trace byte for byte — nothing is generated anew, nothing is shrunk.
`validate_replayable`
reports whether a recorded trace has everything it needs (its identities, its
credential headers, the URL userinfo it omitted, and a host that matches the
live target) before you replay it.

## The rule behind the design

> **Report what was measured, never what was inferred.**

Every counter in `RunStats` has exactly one producer. A flaky finding is one
whose shrink attempt did not reproduce — counted where that was observed, not
derived by subtraction. A request that never reached the wire says nothing
about the API, so it is recorded in the stats and never becomes a finding. The
decisions this rule produced are in the [decision records](adr/index.md).

## Read next

| If you want to | Read |
|---|---|
| Understand the layers and the package map | [Architecture](architecture.md) |
| Follow a DTO from input to output | [Data flow](data-flow.md) |
| See how contracts become strategies | [Strategy compiler](strategy-compiler.md) |
| Pick a strategy, or see what a runner takes from it | [Strategies and runner traits](strategies.md) |
| See which invariants a mode can report, and what a strategy, a producer or an SLA adds | [What a run can find](reportable-invariants.md) |
| See what a request holds, which field it poisons, and how its body and headers go out | [Requests](requests.md) |
| See how a nested body field or array element is named, poisoned and focused | [Field addressing](field-addressing.md) |
| See how a field of several scalar types, such as a `Decimal`, is drawn and judged | [Fields of several types](scalar-unions.md) |
| Write a business rule: its nodes, reading the request, rounding, dates | [Business rules](business-rules.md) |
| Know when the engine calls a value a violation of its `pattern`, `format` or type | [Proving a violation](provable-violation.md) |
| See how a request is sent, checked and reported | [Engine internals](engine-internals.md) |
| Read a finding: its category, severity, observation, evidence and redaction | [Findings](findings.md) |
| See when a response gives away a secret, declared or not | [Secrets in responses](secrets-in-responses.md) |
| See how an endpoint that never answers is told from a slow input or a busy server | [Endpoints that never answer](unresponsive-endpoints.md) |
| Pick a mode and its options | [Execution modes](execution-modes.md) |
| See how `auth` probes a resource from another tenant, and how such a finding is settled | [Tenant isolation](tenant-isolation.md) |
| See how each mode gets past the first answer: run corpus, resilience confirmation | [Run depth](run-depth.md) |
| See how a stateful run draws, how long it keeps going and how it judges a transition | [Stateful depth](stateful-depth.md) |
| See how an identity is logged in, checked, watched, renewed or retired | [Identities and sessions](sessions.md) |
| See what a run does with a logout, a password change or a revocation | [Operations that end the session](session-endings.md) |
| See how the secrets a run knows stay out of what it reads and keeps | [Secrets a run knows](run-secrets.md) |
| Add a runner, a profile, a phase, an oracle, a transport or a body encoder | [Extension guide](extension-guide.md) |
| Call a function, or know what it raises | [API reference](api-reference.md) |
| Know *why* something is the way it is | [Decision records](adr/index.md) |
| Run or extend the suites | [Testing](testing.md) |
