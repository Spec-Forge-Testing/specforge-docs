# Spec Forge Contracts (shared kernel)

`specforge-contracts` is the **single source of truth** for the unified endpoint
contract — the boundary object that travels across the whole pipeline:

```mermaid
flowchart TD
    subgraph Flow ["Execution Pipeline"]
        direction LR
        SI["semantic_inference"] --> CE["contract_assembly<br/><i>(fusion)</i>"]
        CE --> CO["core<br/><i>(adapter)</i>"]
        CO --> CS["specforge_engine"]
    end

    SC[["specforge_contracts<br/><i>(canonical EndpointContract)</i>"]]

    SI -.- SC
    CE -.- SC
    CO -.- SC
    CS -.- SC
```

It is a **dependency-light kernel**: only `pydantic`, no logic, no I/O. Every
stage that produces or fuses the contract imports the same models from here, so
the AI layer, the fusion stage and the orchestrator speak exactly the same shape
and the contract can never drift between them. The execution engine keeps its
own request-shape models — the orchestrator projects the contract onto them —
but takes its shared vocabulary from here: `EndpointRisk` (the engine's
`EndpointRiskContract` is this very class), the `AttackFamily` enum,
`TransitionInvariant`, `ZoneLocation`, `EndpointAccess`, the `SemanticProperty`
expression tree and `EndpointAttack` itself (with its `FieldAttack` hints) are
imported by `specforge_engine`, not copied, so the objects a producer emits
reach the engine untranslated. Payload families are chosen **per field**: each
`field_hints` entry promotes the addressed field to the engine's per-value
hacker contract, carrying that field's `attack_profiles`. There is no
endpoint-wide payload-family selector — the endpoint level only carries focus,
sensitivity and effort.

## Why a separate package?

`semantic_inference` is the most *upstream* module that uses the contract. If the
models lived in `contract_assembly` (a downstream stage), `semantic_inference` would
have to import a downstream package — an inverted dependency, which the
architecture forbids. A neutral kernel sits at the **leaf** of the dependency
graph, so every stage can depend on it while the data flow stays one-directional
and acyclic.

## The model

```python
from specforge_contracts import (
    EndpointContract, EndpointParameters, SchemaProperty,
    EndpointRisk, EndpointAttack, FieldAttack, AttackFamily,
    TransitionInvariant, ZoneLocation, SemanticProperty, PropertyClass,
    EndpointAccess, AccessPolicy, AttributeRequirement,
)
```

The expression-tree node types behind `SemanticProperty` (`FieldReference`,
`LiteralExpression`, `BinaryOperation`, `LogicalCombination`, `Conditional`,
`Aggregation`, `RegexMatch`, `Rounding`, and the `PropertyExpression` union),
with `ReferenceSource` (the `source` a `FieldReference` may read from) and
`MAX_ROUNDING_DIGITS` (12), live in `specforge_contracts.semantic`. What each node
means when a rule is judged is on
[Business rules](../specforge-engine/business-rules.md).

`EndpointContract` holds the routing identity (`method`, `path_url`) plus two
kinds of content, each with its own wire dialect:

| Section | Model | What it says | Wire names |
| --- | --- | --- | --- |
| `parameters` (path/query/header), `body` | `SchemaProperty` | The request shape as JSON Schema, refined by the LLM with the constraints the spec leaves implicit | camelCase aliases (`minLength`), snake_case in Python |
| `risk` | `EndpointRisk` | How critical and sensitive the endpoint is: score, criticality, sensitivity, auth surface, write operation, external side effects; the last two are `null` when not judged, which the safety guard reads differently from `false` | snake_case, no alias |
| `attack` | `EndpointAttack` | Where to focus, which fields are sensitive, how hard (`aggressiveness`, `mutation_depth`), and the per-field hints in `field_hints` keyed by `zone.field` (`FieldAttack`) — each hint carries the payload families (`attack_profiles`) for that field | snake_case, no alias |
| `transitions` | `TransitionInvariant` | What a follow-up request must observe after this endpoint succeeds: expected statuses, echoed fields, trigger statuses | snake_case, no alias |
| `semantic_properties` | `SemanticProperty` | Business rules as a closed expression tree of eight node kinds discriminated by `kind`; a `field_ref` of a response rule may read the request with `"source": "request"` | snake_case, no alias |
| `access` | `EndpointAccess` | Who may call the endpoint (`policy`: `public` / `authenticated` / `owner_only` / `role_only`); for `owner_only`, the `owner_bundle` naming the state-link bundle the endpoint consumes whose producing identity is the owner; for `role_only`, the `required_roles`, any one of which admits a caller, and optionally `required_attributes`, what the caller must also hold | snake_case, no alias |
| `seed_cases` | `SeedCase` | At most `MAX_SEED_CASES` (20) exact requests to send: an `id`, a `description`, the `values` by field, optionally the outcome it `expects` (`accepted` or `rejected`) with its `grounds`, and the `rule`, the `id` of the business rule it puts to the test | snake_case, no alias |

The rule behind the two dialects: a word that exists in JSON Schema is spelled
the way JSON Schema spells it; a word that is Spec Forge's own is snake_case and
has no alias, so `riskScore` is a hallucination, not an alternative spelling.
Per-field attack hints live in `attack.field_hints`, never inside a
`SchemaProperty`, which keeps the schema fragments pure JSON Schema.

The six Spec Forge sections are **optional**: a producer that knows nothing
beyond the schema still emits a valid contract, and an unset section is absent
from the wire.

`EndpointAccess` carries one internal invariant per qualifier, and the two are
symmetric: `owner_bundle` is required exactly when `policy` is `owner_only`, and
`required_roles` exactly when `policy` is `role_only`; each is rejected under any
other policy, so an endpoint never names a bundle or a role its policy does not
use. `required_roles` is a non-empty list of non-empty roles, none named twice. A
contract written with the single `required_role` is still read, as a list of that
one role; naming both is rejected. `AccessPolicy` is a closed `StrEnum` (`public`, `authenticated`,
`owner_only`, `role_only`). A role is an exact, case-sensitive string: there is
no hierarchy, so `admin` is not satisfied by `Admin` or by a broader role.

A `role_only` policy may also carry `required_attributes`, an
`AttributeRequirement`: `names`, a non-empty list of attributes as the code names
them (a user flag such as `is_verified`, a claim), none blank nor named twice, and
`grounds`, what they rest on, apart from the policy's own. It is optional, and
rejected under any other policy. A contract without it dumps, and fingerprints, as
before. How the engine reads the names, and who it crosses, is on
[Execution modes](../specforge-engine/execution-modes.md#required-attributes).

## Design invariants

- **Pure JSON Schema vocabulary in `SchemaProperty`** (`type`, `minimum`,
  `maximum`, `pattern`, `enum`, `minLength`/`maxLength`, `minItems`/`maxItems`,
  `items`, `properties`, `required`, `format`) so engines compile it natively.
- **Closed vocabularies everywhere else**: attack families (`AttackFamily`), risk levels, zones,
  operators and node kinds are `Literal` sets, so an unknown value fails
  validation instead of reaching the engine.
- **`extra="forbid"`** on every model, so a hallucinated keyword fails
  validation, forcing the LLM to self-correct.

> `contract_assembly` re-exports `EndpointContract` under its historical name
`UnifiedEndpointContract` (a backward-compatible alias).

## Development

The package supports Python 3.10+. Consumers add it to their test path
(`pythonpath = ["src", "../contracts/src"]`) and install it in their runtime image.
`specforge_engine` goes one step further and declares it as a runtime dependency
(`specforge-contracts>=0.5.0`), so its CI job and its `fixtures-api` Docker image
install `lib/contracts` first — which is why that image is built from the
repository root. Installation, test and lint commands are centralized in
[Contributing & Testing](../../developer-guide/contributing.md).
