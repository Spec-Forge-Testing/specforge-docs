# Semantic Inference — Decision records

Decisions taken while building `semantic_inference` that are not obvious from
reading the code, and that someone would otherwise be tempted to undo. Each
record states the situation that forced the decision, what was decided, the
alternative that was rejected, and what it costs.

They are append-only and numbered in the order they were written down. A record
is never edited to reflect a later change of mind — a new record supersedes it.

!!! info "The rule these decisions answer to"
    **What the code or the OpenAPI document declares is handed to the model,
    never left for it to guess.** The model infers what only reading the code
    can tell; everything already written down reaches it as evidence.

## How to use this section

These records explain **why** the inference module works the way it does; they
are not the current API reference. Start with the [module overview](../index.md)
and reference pages for current behavior. Use the ADRs when you need the
constraints, alternatives or trade-offs behind a decision.

!!! tip "Choose a path"
    - **Understand the module:** start with the [module overview](../index.md).
    - **Find current behavior:** use the module's reference pages.
    - **Understand a design choice:** choose an area under [Where a decision
      lives](#where-a-decision-lives), then open its records.
    - **Find a specific ADR:** search the [full index](#full-index).

## Where a decision lives

Numbers stay global across the whole site and are never reused — the number
tells you when it was written, the file tells you what it governs. A number
missing here belongs to another module; what an inferred contract adds to a run,
measured, is the engine's [ADR-147](../../specforge-engine/adr/measurement.md#adr-147).

| File | Area | Covers |
| --- | --- | --- |
| [prompts.md](prompts.md) | the contract prompt | What the prompt carries besides the handler's code, and what it asks the model for |

## Full index

| | Area | Decision |
| --- | --- | --- |
| [ADR-093](prompts.md#adr-093) | prompts | The prompt carries the declared security requirement and request-type constraints |
| [ADR-136](prompts.md#adr-136) | prompts | The model is asked for plausible examples and defaults per field, never identifiers |
| [ADR-244](prompts.md#adr-244) | prompts | The prompt asks for the rules a response must keep, the refusals a state implies, and the access policy the authorization code enforces |
