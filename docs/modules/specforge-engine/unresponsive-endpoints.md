# Endpoints that never answer

An endpoint can hang on every request while the rest of the API answers: a lock
never released, a call to a dependency that never returns, a handler stuck in a
loop. Its requests time out, the streak of transport failures trips, and the API
still answers its liveness probe. A `stateless` run tells that endpoint apart from
an overloaded target and from an input that makes the server slow, and reports it
as one finding of the invariant `unresponsive_endpoint`. The decision behind it is
[ADR-233](adr/runners.md#adr-233), with its three sends and their waits in
[ADR-251](adr/runners.md#adr-251).

| | |
| --- | --- |
| Invariant | `unresponsive_endpoint`: category `crash`, severity `high`, label *Endpoint unresponsive* |
| Rule | intrinsic: *an endpoint must answer its minimal valid request within the request timeout*; its id repeats the invariant |
| Cut | the endpoint stops with `endpoint_unresponsive` (`TruncationReason.ENDPOINT_UNRESPONSIVE`), and the run goes on with the next endpoint |
| Modes | `stateless` only; `performance` keeps cutting the same hang `infrastructure_abort` |

## How the run decides { #decision }

A pass counts its consecutive target failures (`timeout`, `availability`,
`connection_dropped`). At `MAX_INFRA_FAILURES` (5) it settles the streak
(`judge_streak`, `runtime/fuzzers/stateless/streak_verdict.py`):

```mermaid
flowchart TD
    trip["streak of 5 target failures"] --> live{"liveness probe answers?"}
    live -- no --> down["cut target_down"]
    live -- yes --> judged{"every failure already a finding?"}
    judged -- yes --> go["keep exploring"]
    judged -- no --> kept{"every unjudged failure a timeout the pass kept?"}
    kept -- no --> abort["cut infrastructure_abort"]
    kept -- yes --> c1["send the minimal valid request"]
    c1 -- answered --> timeouts["each kept timeout becomes input_induced_timeout,<br/>rule request; keep exploring"]
    c1 -- timed out --> wait1["wait one request timeout"]
    wait1 --> c2["send it a second time"]
    c2 -- answered --> timeouts
    c2 -- failed, no timeout --> live3{"liveness probe answers?"}
    live3 -- no --> down
    live3 -- yes --> abort
    c2 -- timed out --> wait2["wait twice the request timeout"]
    wait2 --> c3["send it a third time"]
    c3 -- answered --> timeouts
    c3 -- failed, no timeout --> live3
    c3 -- timed out --> live2{"liveness probe answers?"}
    live2 -- no --> down
    live2 -- yes --> unresp["one unresponsive_endpoint finding;<br/>cut endpoint_unresponsive"]
```

**The minimal valid request is the control.** It is the endpoint's simplest
payload that meets its contract (`minimal_valid_payload`): nothing in it can make
a correct server slow. When it answers in time, the timeouts were the inputs'
doing, and each becomes an `input_induced_timeout` finding with the rule
`request`, as [Findings](findings.md#states) describes.

**Two more chances, each after a longer pause.** When the control times out, the
run waits one request timeout (the run's `timeout_s`) and sends it again; when that
one times out too, it waits twice the request timeout and sends it a third time.
The run's own requests may still be running inside the API: a server with few
workers keeps them busy until each of the hung requests gives up. The pauses let
the API drain the load the run put on it, so an endpoint that was only busy
answers a later control and its timeouts are judged per input as above.

**The pauses are bounded.** No single pause lasts more than 30 seconds
(`UNRESPONSIVE_MAX_PAUSE_S`), however long the request timeout, and all of them
together, across every endpoint of the run, no more than 120 seconds
(`UNRESPONSIVE_DRAIN_BUDGET_S`). Once that budget is spent, the controls left go
out without a pause.

**The API must still be alive.** A third control that times out is followed by a
second liveness probe. A later control that fails without timing out (a refused
connection, a dropped one) probes the target too: down, it is `target_down`;
alive, the failure judges nothing and the endpoint is cut `infrastructure_abort`.
A target that stopped answering is cut `target_down`, as any dead target is. Only an endpoint that hangs
three times on its simplest request while the API answers is unresponsive.

**A cancellation wins.** A pause wakes as soon as the run is cancelled, and a
cancellation that lands before a later control, or before or during the second
probe, cuts the endpoint `cancelled`.

## What the run reports { #report }

The run records **one** finding on the third control, under the identity the pass
was sending as, and drops the timeouts the streak kept: they are symptoms of the
same hang, not separate defects. Its `observed` is the time the control waited, in
milliseconds; it has no `location` and no `marker`. The core's summary reads
*"GET /reports did not answer the simplest request its contract allows within
10000 ms, sent three times while the API kept answering."*

The endpoint's `truncation` is `endpoint_unresponsive`, and so is the run's: its
status is `truncated` and its signal `degraded` with `run_truncated`, the
`run.truncation.endpoint_id` naming the endpoint. The next endpoints are explored
as usual, so a run with one hung endpoint still verifies the rest of the API.

**Confirming it.** The finding is confirmed like any other, by re-sending its
request ([Findings](findings.md#states)): it is `confirmed` when the re-sent
minimal request times out again, and `flaky` when the endpoint has started
answering. In a run cut `target_down`, it is not re-sent to a target that just
came back: it stays `unverified` ([Findings](findings.md#target-down)). A shrink
treats a candidate that times out as one that reproduces the
finding, within the shrink's own timeout budget
([Shrink limits](shrink-limits.md)). A replay judges without the contract and
cannot see the invariant again, so it leaves such a finding `inconclusive`.

**What it costs.** At most three control requests, two pauses (one and two
request timeouts, within the bounds above) and one more liveness probe per hung
endpoint: with the default 10-second timeout, about a minute before the run moves
on.

## Where to change what { #where-to-change }

| To change | Where |
| --- | --- |
| How a tripped streak is settled | `judge_streak`, `runtime/fuzzers/stateless/streak_verdict.py` |
| What each verdict does to the pass | `_AFTER_STREAK_VERDICT`, `runtime/fuzzers/stateless/folding.py` |
| The finding and its violation | `record_unresponsive`, `unanswered_request_violations`, `runtime/fuzzers/stateless/unresponsive_endpoint.py` |
| Which runners judge an endpoint unresponsive | `judges_unresponsive` on `StatelessFuzzer`, set by `StatelessRunner` (`runtime/runners/stateless.py`) |
| The streak length | `MAX_INFRA_FAILURES`, `constants.py` |
| How many controls, and how long each pause | `UNRESPONSIVE_CONTROLS`, `UNRESPONSIVE_MAX_PAUSE_S`, `UNRESPONSIVE_DRAIN_BUDGET_S`, `runtime/fuzzers/stateless/constants.py` |
| The pause, and the run's wait budget | `PassContext.pause`, `drain_budget`, `runtime/fuzzers/stateless/state.py` |
