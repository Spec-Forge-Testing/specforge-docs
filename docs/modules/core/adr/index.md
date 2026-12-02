# Core — Decision records

Decisions taken while building the core that are not obvious from reading the
code, and that someone would otherwise be tempted to undo. Each record states
the situation that forced the decision, what was decided, the alternative that
was rejected, and what it costs.

They are append-only and numbered in the order they were written down. A record
is never edited to reflect a later change of mind — a new record supersedes it.

!!! info "The rule these decisions answer to"
    **The core is a black box: everything crosses an explicit contract, nothing
    by import.** No frontend reaches into the core, and the core reaches into no
    frontend; a client drives it over one channel and the core answers. When a
    shortcut would let two parties learn about each other any other way, the
    contract wins.

## How to use this section

These records explain **why** the core works the way it does; they are not the
current protocol reference. Start with the [core overview](../index.md) and
the [protocol reference](../protocol/index.md) for current behavior. Use the
ADRs when you need the constraints, alternatives or trade-offs behind a
decision.

!!! tip "Choose a path"
    - **Understand the core:** start with the [core overview](../index.md).
    - **Find current behavior:** use the [protocol reference](../protocol/index.md)
      and the core reference pages.
    - **Understand a design choice:** choose an area under [Where a decision
      lives](#where-a-decision-lives), then open its records.
    - **Find a specific ADR:** search the [full index](#full-index).

## Where a decision lives

The records are split by area. Numbers stay global across the whole site and are
never reused — the number tells you when it was written, the file tells you what
it governs. A number missing here belongs to another module:
[ADR-148](../../specforge-engine/adr/findings.md#adr-148), the engine's invariant
registry, classifies what the report shows;
[ADR-159](../../specforge-engine/adr/strategies.md#adr-159), the runner traits the
effects matrix is derived from;
[ADR-167](../../specforge-engine/adr/findings.md#adr-167), the refuted finding the
report lists; [ADR-199](../../specforge-engine/adr/strategies.md#adr-199), what
a run can find, which `fuzz_options` publishes;
[ADR-202](../../specforge-engine/adr/findings.md#adr-202), the LLM suspicions the
report lists apart; [ADR-204](../../specforge-engine/adr/measurement.md#adr-204),
what a producer's contract adds and the account of its items; and
[ADR-207](../../specforge-engine/adr/runners.md#adr-207), how a stateful finding
replays alone, are the engine's.

| File | Area | Covers |
| --- | --- | --- |
| [core.md](core.md) | the headless core | Unprobed reasons, dependency gateways, the busy guard, cancelled-run evidence, oracle scope, breached-run evidence, engine option precedence, when the inference gateway loads, the report's labels for the engine's outcomes, the run's URL, a finding's summary, replay verdicts per defect, presets, examples per endpoint, the deleted-resource transition, when a run is clean, a finding's replay behind witnesses, comparison scope, refusing a run that lacks a requirement or would verify nothing, the defect that covers an LLM suspicion, a run whose credentials were refused, saved presets and a run's preset tag, why an analysis's replay is inconclusive |
| [inference.md](inference.md) | contract production | Adopting a produced contract, the inference cache, approval and the spend cap, watching and cancelling production, grounding a rule in a quote, a rule its own contract contradicts, a seed case that names its rule, a pattern the code checks on a transformed field, the attributes an access policy requires |
| [protocol.md](protocol.md) | the wire | How fixtures are captured, how versions are matched, one name and `null` for every reader, how `shutdown` ends a session, the strategy's one name, the `0.2` series |

## Full index

| | Area | Decision |
| --- | --- | --- |
| [ADR-069](core.md#adr-069) | core | A targeted endpoint records why the run had nothing to probe |
| [ADR-070](core.md#adr-070) | core | One importer per optional library: the dependency gateways |
| [ADR-071](core.md#adr-071) | core | The busy guard registers only the operations that use the session |
| [ADR-072](core.md#adr-072) | core | A cancelled run keeps and persists its evidence |
| [ADR-073](protocol.md#adr-073) | protocol | Protocol fixtures are captured, not written |
| [ADR-074](protocol.md#adr-074) | protocol | Protocol versioning by exact equality, not negotiation |
| [ADR-085](protocol.md#adr-085) | protocol | Every reader of a run says the same thing under the same name |
| [ADR-087](core.md#adr-087) | core | A run declares its oracle scope, and a comparison across scopes is inconclusive |
| [ADR-088](core.md#adr-088) | core | A run that breached the safety guard is persisted with its evidence |
| [ADR-094](protocol.md#adr-094) | protocol | Version negotiation within the series, from a floor |
| [ADR-095](protocol.md#adr-095) | protocol | `shutdown` drains: cancel, wait, answer last, exit |
| [ADR-096](core.md#adr-096) | core | Engine options resolve request over project over default, and credentials never ride them |
| [ADR-097](core.md#adr-097) | core | The `ai` gateway loads on first use, once, with a single owner |
| [ADR-098](inference.md#adr-098) | inference | A produced contract is adopted only if it names, fuses and projects for its endpoint |
| [ADR-099](inference.md#adr-099) | inference | The inference cache is a proxy in front of the model, keyed by what shapes the prompt |
| [ADR-100](inference.md#adr-100) | inference | No inference without an approved estimate, and a predictive cap |
| [ADR-101](inference.md#adr-101) | inference | Production is visible, bounded and cancellable, and a cancelled production leaves no run |
| [ADR-125](core.md#adr-125) | core | The report names an accepted invalid input and an endpoint the engine could not explore |
| [ADR-139](core.md#adr-139) | core | The report names five security findings and ranks them right after a server error |
| [ADR-146](core.md#adr-146) | core | The run's URL is composed once, with the specification's server path, and a follow-up keeps its trigger's server |
| [ADR-153](core.md#adr-153) | core | A finding's one-sentence summary is told by the core when it reads the finding, by one strategy per invariant |
| [ADR-154](core.md#adr-154) | core | A replay is judged per recorded defect, and a defect its oracles cannot see is never ruled resolved |
| [ADR-155](protocol.md#adr-155) | protocol | One strategy name inside, the former name only at the border |
| [ADR-160](core.md#adr-160) | core | Presets are catalog data a client chains, not a parameter |
| [ADR-161](core.md#adr-161) | core | Examples per endpoint resolve by one rule, and a count a runner ignores is refused |
| [ADR-168](core.md#adr-168) | core | A `DELETE` invalidates what it consumes, and a deleted-resource transition is derived from the contract where its probe can be built |
| [ADR-189](protocol.md#adr-189) | protocol | The `0.2` series serves only itself and carries no compatibility surface |
| [ADR-190](core.md#adr-190) | core | A run cut short, or one that left an endpoint's requests unanswered, is never clean |
| [ADR-194](core.md#adr-194) | core | A finding's replay earns `possibly_resolved` behind witnesses, and says why when it cannot |
| [ADR-195](core.md#adr-195) | core | A comparison rules each defect within the endpoints the later run exercised |
| [ADR-197](inference.md#adr-197) | inference | The cost cap holds an inference's worst case |
| [ADR-201](inference.md#adr-201) | inference | A model's rule is stated only when its quote is found in what the model was shown, and a keyword's quote is about that keyword |
| [ADR-213](core.md#adr-213) | core | A run that lacks what its mode requires is refused before it is produced, and one that would verify nothing is refused with the endpoints and why |
| [ADR-215](core.md#adr-215) | core | An LLM suspicion names the confirmed defect that already covers it, by the same request or the same field, and stays listed |
| [ADR-217](core.md#adr-217) | core | A run whose credentials a targeted endpoint refused on every response is never clean |
| [ADR-218](core.md#adr-218) | core | A user's presets are saved in their own store as runs checked like a fuzz request, and a run carries its preset as an uninterpreted tag |
| [ADR-219](inference.md#adr-219) | inference | A model's rule its own contract contradicts rests on an assumption |
| [ADR-234](core.md#adr-234) | core | An analysis's replay says why each verdict is inconclusive, and keeps the reason with the verdict |
| [ADR-242](inference.md#adr-242) | inference | A seed case may name the rule it tests, and a case its own rule contradicts is left out |
| [ADR-243](inference.md#adr-243) | inference | A pattern rule the quoted code checks only on the field transformed rests on an assumption |
| [ADR-250](inference.md#adr-250) | inference | An attribute founds a defect only from what the operation publishes |
