# Fields of several types

Some fields take a value of one of several scalar types. FastAPI and Pydantic
declare a `Decimal` as a number or a string, so a client may send `12.5` or
`"12.50"`; an OpenAPI 3.1 schema may say `type: [integer, string]` outright. The
engine models such a field as a **union of scalars**: one field contract with two
or more branches, each a scalar type with its own keywords. This page covers what
counts as a union, what the field contract looks like, how each phase draws for it
and how the oracles judge a value against it. The decision behind it is
[ADR-229](adr/models.md#adr-229).

## What becomes a union { #what-becomes-a-union }

The core's projection (`core/.../services/fuzz/projection/union.py`) turns two
spellings of the specification into one field contract:

| The specification says | The field contract holds |
| --- | --- |
| `anyOf` whose branches each declare one scalar type | `anyOf` with one branch per distinct alternative |
| a list of scalar types, `type: [number, string]` | `anyOf` with one branch per type; each keyword beside the list goes to the one branch whose type takes it |
| either of them with a `null` alternative | the same, with `nullable: true` on the field |

A branch type is one of `SCALAR_TYPES`: `string`, `integer`, `number`, `boolean`.
A Pydantic `Decimal` projects to:

```json
{"anyOf": [{"type": "number"}, {"type": "string", "pattern": "^(?!^[-+.]*$)[+-]?0*\\d*\\.?\\d*$"}],
 "required": true}
```

Anything else is no union: it is read like any other schema, and a field the
compiler cannot model is excluded with its reason ([Strategy compiler](strategy-compiler.md#where-a-rejection-becomes-an-exclusion-and-where-it-does-not)):

- `oneOf`, which says *exactly one* branch matches: the engine would have to draw a
  value that matches no other branch, which a numeric text and a number cannot
  promise;
- `anyOf` beside `allOf` or `oneOf` on the same schema;
- a branch that is an object or an array, or declares no type;
- a type list holding `object` or `array`;
- a keyword on the field that neither the union nor exactly one branch can carry;
- a single type once `null` is set aside: `anyOf: [{type: string}, {type: null}]`
  stays a nullable string.

A top-level parameter declared as a union is fuzzed like any other: the policy
boundary's *"missing a 'type' field"* refusal is for a parameter that declares
neither a type nor a union.

## The field contract { #the-contract }

`BaseStrategyContract.any_of` (alias `anyOf`) holds the branches. A union node and
its branches split the keywords:

| On the union node | On each branch |
| --- | --- |
| `anyOf` (two branches or more), `required`, `nullable`, `default`, `examples`, the provenance marks | `type` and the keywords its type allows: `enum`, `minimum`, `maximum`, `multipleOf`, `minLength`, `maxLength`, `pattern`, `format` |

The model refuses a union that breaks that split (`_bound_union`): `anyOf` beside
`type` on one node, fewer than two branches, a branch whose type is not a scalar,
or a branch carrying `properties`, `items`, `required` or `nullable`. The policy
boundary checks the node against `ALLOWED_FIELDS_FOR_UNION`
(`ALLOWED_FIELDS_FOR_UNION_HACKER` under `security` and `exposure`, which add the
attack knobs) and each branch against its type's own list, so a misplaced keyword
is a `PolicyError` naming *"a union of types under 'anyOf'"*. The engine's dialect
still collapses a type list to one type: the union is always spelled `anyOf` by the
time a contract reaches the compiler.

**A producer refines one branch.** When a producer's contract gives the field a
`type` that matches exactly one branch, the keywords it gives for that type refine
that branch (`minimum: 0.01` lands on the `number` branch of a `Decimal`), and its
seeds land on the node. Whatever else it gives is dropped, and a refinement the
engine would refuse leaves the specification's union as it was (`refined_union`).
When a model's contract is adopted, what was dropped is noted: a
`producer_notes[]` entry of kind
[`union_refinement_dropped`](../core/protocol/vocabularies.md#producer-note-kind),
when the type it gave names no single branch (or it gave keywords and no type), or
the engine cannot read the union with those keywords on the branch of that type.

`SchemaView.branches` and `SchemaView.declared_types` read a union in the
compiler; `shared/union_branches.py` (`is_union`, `union_branches`,
`declared_types`, `first_branch`, `some_branch`) reads it everywhere else.

## How each phase draws for it { #phases }

| Phase | What a union field draws |
| --- | --- |
| `valid` | One branch per draw. The first numeric branch takes `UNION_NUMERIC_SHARE_PERCENT` (70) percent of the draws and the others share the rest evenly; without a numeric branch every branch takes an even share. A `Decimal` field mostly receives amounts, and its text branch still gets tried. The spec's seeds keep their `SEED_SHARE_PERCENT` (20) share on top. |
| `boundary` | The edge values of every branch that has one; no boundary variant when none has. A `stateless` run sends every branch's listed edges once, branch after branch ([Requests](requests.md#boundary-edges)). |
| `invalid` | Only values **no** branch accepts (below). |
| `attack` | The base payloads of every branch's type, in branch order. |

**Invalid means invalid for every branch.** A value one branch rejects but another
accepts would be sent as invalid and accepted by a correct server, so the invalid
phase keeps only what breaks the whole union:

| On a JSON body (the wire carries types) | On a query, path, header or form value (the wire carries text) |
| --- | --- |
| a text, unless a branch is a `string` | a text no branch reads leniently, unless a branch is a `string` |
| an integer, unless a branch is numeric; a boolean, unless a branch is `boolean`; an object; an array | nothing typed: every value travels as text |
| each branch's constraint breakers (an out-of-range integer, an empty, over-long, out-of-enum or pattern-breaking text) that every other branch rejects too | none |
| `null`, when the field is not nullable and `null` is wrong for every branch's type | the same |

A `Decimal` body field therefore draws objects, arrays, booleans and the texts its
pattern refuses; a `Decimal` query parameter has no invalid draw at all, since any
text could be its string branch.

## How a value is judged { #judging }

| Where | The rule |
| --- | --- |
| Response conformance | A value conforms when some branch's type takes it; `null` only when the union is nullable. |
| A request value, provably outside the contract | It breaks the union only when no branch validates it. Its mismatch cites `anyOf` with every branch as the expected value. |
| The shape of a value (`pattern`, `format`) | A value some branch takes by its type must meet the shape of one such branch. |
| A seed or a seed case's value | It fits when it fits some branch's type; one that fits none is dropped as `wrong_type`, *"amount takes a number or string"*. |
| A text read off the wire | Read as the first branch, in declared order, whose reading keeps its shape; left as sent when none does. `"12.50"` in a query reads as the number `12.5` for `number` then `string`. |

**A union field never rotates.** The [control requests](control-requests.md#rotation)
that rotate strings keep a union field as drawn, as they keep a composed schema: a
rotated numeric text may stop being a number, and the control would then test
something else. A typed field beside it still rotates.

## Where to change what { #where-to-change }

| To change | Where |
| --- | --- |
| Which specification schemas become a union | `union_of`, `union_of_types`, `core/.../services/fuzz/projection/union.py` |
| What a branch may declare | `SCALAR_TYPES`, `models/schema.py`; `_check_union_branch`, `models/contracts/strategies/base.py` |
| What the union node may carry | `_union_fields`, `models/contracts/normalization.py` |
| The share of the numeric branch | `UNION_NUMERIC_SHARE_PERCENT`, `constants.py`; `branch_shares`, `strategy_compiler/fields/default/union.py` |
| What the invalid phase sends | `_wrong_union`, `_union_breaking_constraints`, `strategy_compiler/fields/default/invalid.py` |
| How a text on the wire is read | `_read_text`, `shared/wire/carried.py` |
