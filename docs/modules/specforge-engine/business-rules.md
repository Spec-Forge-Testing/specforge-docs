# Business rules

A **business rule** says what an endpoint must do beyond the shape its schema
declares: a total is the sum of its lines, a withdrawal never pays out more than
was asked, an end date comes after its start. A contract carries its rules in
`semantic_properties`, each one a `SemanticProperty` of the contracts kernel. A
model infers them from the handler's code, or an author writes them in a fixture
contract. The engine judges each one with the `semantic_property` oracle, and a
`2xx` that breaks one is a finding that cites it.

This page is the vocabulary a rule is written in and what each part means when it
is judged. How the oracle walks a rule, and how it reports the rules it could not
decide, is on
[Engine internals](engine-internals.md#how-a-semantic-property-is-evaluated).

## A rule

| Field | Holds |
| --- | --- |
| `id` | The rule's name, unique in its contract. A finding's `rule_id` repeats it, and a seed case names it in `rule`. |
| `description` | One sentence for a person. Never compared. |
| `property_class` | `input_constraint` or `response_invariant` (below). |
| `expression` | A tree of the eight node kinds below. The rule holds when it evaluates to `true`. |
| `grounds` | What the rule rests on, `stated` with a quote or `assumed` ([Grounding a model's rules](../core/grounding.md)). |

The class says what the rule's field references read:

| `property_class` | A reference reads | Judged on |
| --- | --- | --- |
| `input_constraint` | The request sent: path parameters, body, query and headers in one namespace | Every `2xx`; a `2xx` to a request that breaks it is a finding |
| `response_invariant` | The response body; with `"source": "request"`, the request sent ([below](#request)) | Every `2xx` |

## The expression { #nodes }

An expression is built from eight node kinds only, told apart by `kind`. Anything
else fails validation, so nothing a model writes is ever executed.

| `kind` | Fields | Evaluates to |
| --- | --- | --- |
| `field_ref` | `field`, a dotted path (`data.id`, `lines.0.amount`); optional `source` | The field's value; a key on an array maps over its elements ([Field addressing](field-addressing.md#indexes)) |
| `literal` | `value`: a string, a number, a boolean or `null` | The value |
| `binary_op` | `operator` (`+ - * / == != < <= > >=`), `left`, `right` | The arithmetic or the comparison |
| `aggregation` | `function` (`sum`, `count`, `avg`, `min`, `max`, `length`), `over`: a `field_ref` | The reduction over a list; `length` also measures a string |
| `conditional` | `condition`, `if_true`, `if_false` | The branch the condition picks |
| `logical` | `operator` (`and`, `or`, `not`), `operands` | Three-valued `and`/`or`/`not`; `not` takes one operand, the others at least two |
| `matches` | `value`, `pattern` | Whether the text holds a match of the pattern, read as the schema keyword `pattern` reads it |
| `round` | `value`, `digits` (`0` to `12`, default `0`) | The number rounded to `digits` decimal places ([below](#round)) |

A rule is broken only when its expression evaluates to exactly `false`. Anything
the evaluator cannot decide, a missing field, a comparison of unlike types, a
division by zero, is **undetermined**, and a rule that stays undetermined is never
a finding.

## Reading the request from a response rule { #request }

Some rules relate what was sent to what came back: a withdrawal pays out no more
than the amount asked, a conversion returns the amount sent times the rate, a
created record returns a field as it was sent. A `field_ref` in a
`response_invariant` reads the request when it says `"source": "request"`:

```json
{"id": "paid-at-most-asked", "description": "A withdrawal pays out no more than was asked",
 "property_class": "response_invariant",
 "expression": {"kind": "binary_op", "operator": "<=",
   "left": {"kind": "field_ref", "field": "paid"},
   "right": {"kind": "field_ref", "field": "amount", "source": "request"}}}
```

Without `source`, a reference reads the rule's own scope: the response for a
response rule, the request for an input rule. In an `input_constraint` the source
is redundant, and adoption drops it. `request` is the only source.

**It names a field the request declares.** The reference is written as an input
rule writes it: a body field by its dotted path as the body schema shapes it, a
parameter by its name. A name no zone of the request declares fails the contract's
projection, and a model's rule that names one is left out with a `producer_notes[]`
entry of kind [`unknown_field`](../core/protocol/vocabularies.md#producer-note-kind).

**It is judged only on a request sent as declared.** The request a response rule
reads must have been sent with every field as its contract declares it, its body as
declared, and a credential when the endpoint requires authentication, and it must
poison no field on purpose. On any other request, every reference to the request
is undetermined, so the rule is decided only when the rest of it decides it
alone. A wrong value the fuzzer sent can never read as the server's wrong answer
([ADR-237](adr/models.md#adr-237)).

**A value it cannot pin down is undetermined.** A field the request did not send,
a value of another type than its field declares, or a name sent in two zones with
two different values (the body and the query both carry `amount`) leaves the
reference undetermined. The same value in both zones is read once.

**The finding says which value came from the request.** In the observation, a
value read from the request is keyed `request:<path>`, beside the response's own
keys, and the summary sentence says so:

```json
"observation": {"observed": {"paid": 9, "request:amount": 5}, "marker": "response_invariant"}
```

> `POST /withdrawals` answered 200 although its rule `paid-at-most-asked` does not
> hold: `paid = 9`, `amount` in the request = 5.

A sensitive field is redacted under its `request:` key as it is under its bare
name: the prefix never hides a secret's name from the redaction.

## Numbers, rounding and dates { #arithmetic }

A numeric string (`"19.90"`) takes part in arithmetic, ordering and aggregation as
an exact decimal, as described on
[Engine internals](engine-internals.md#how-a-semantic-property-is-evaluated).

### Float noise { #float-noise }

A JSON float is binary, and arithmetic on it moves its last digits: `0.1 + 0.2` is
`0.30000000000000004`. A comparison (`==`, `!=`, `<`, `<=`, `>`, `>=`) between two
different numbers, one of them a float, that lie no further apart than one part in
10^12 of the larger is **undetermined**. A rule such as `total == subtotal + tax`
is then neither broken nor kept by a server that computes in floats. Two numbers
further apart, or two decimals and integers, compare exactly.

### Rounding { #round }

`round` rounds a number to `digits` decimal places, exactly, in decimal: a rule
such as "the total is the subtotal plus its tax, to the cent" is written
`total == round(subtotal * 1.21, 2)`.

```json
{"kind": "binary_op", "operator": "==",
 "left": {"kind": "field_ref", "field": "total"},
 "right": {"kind": "round", "digits": 2,
   "value": {"kind": "binary_op", "operator": "*",
     "left": {"kind": "field_ref", "field": "subtotal"},
     "right": {"kind": "literal", "value": 1.21}}}}
```

**A tie is undetermined.** A value exactly halfway between two results (`2.345` to
two places) rounds up under one rounding mode and down under another, and the rule
cannot say which mode the server uses. So does a JSON float that lies within
binary noise of a tie, one part in 10^12 of its size: a float computed from two
amounts rarely lands on a tie exactly even when the amounts do. A decimal or an
integer is exact and has no such margin. A JSON number, a numeric string or the
result of other arithmetic can be rounded; anything else is undetermined
([ADR-238](adr/engine.md#adr-238)).

### Days between two dates { #dates }

`-` between two ISO 8601 texts of the same shape gives the days from the right one
to the left one:

| Both operands | `-` gives |
| --- | --- |
| Dates, `2026-03-01` | Whole days, an integer |
| Date-times without a zone, `2026-03-01T09:30` or with seconds and up to six fractional digits | Days, an exact decimal (`0.5` for twelve hours) |
| Date-times with a zone, `Z` or `+02:00` | Days, an exact decimal, across zones |

A date minus a date-time, or a date-time with a zone minus one without, is
undetermined: the rule cannot know which day or which zone the other one means. A
text that looks like a date but names none (`2026-02-30`) is not a date. The
other operators compare dates as they compare any text
([ADR-239](adr/engine.md#adr-239)).

## Equality between a list and a value

`==` and `!=` between a list or an object on one side and a string, a number or a
boolean on the other are undetermined. Such a rule compares the wrong thing (a
field the response wraps in a list, a model writing `items == 3` for a count), and
"not equal" would accuse the server of it. Two lists, two objects, and either one
against `null`, are compared as values.

## A seed case that names its rule { #seed-cases }

A seed case may name, in `rule`, the `id` of the rule it puts to the test. The
request that sends the case judges that rule first, so when it breaks, the finding
cites the rule the case was written for. On adopting a model's contract, a case
whose rule no single rule answers to, or whose own input rule decides its values
against what it expects, is held to that rule
([Grounding a model's rules](../core/grounding.md#seed-cases)).

## Where to change what

| To change | Where |
| --- | --- |
| The node kinds and their fields | kernel `specforge_contracts/semantic.py` |
| How a node evaluates | `runtime/oracles/semantic/evaluator.py` |
| How two operands combine, float noise included | `runtime/oracles/semantic/binary_operations.py` |
| Rounding and its ties | `runtime/oracles/semantic/rounding.py` |
| Which texts are dates, and the days between them | `runtime/oracles/semantic/moments.py` |
| What a response rule reads from the request | `runtime/oracles/semantic/read_back.py`, `runtime/oracles/declared_request.py` |
| Which fields a reference may name | core `services/fuzz/projection/semantic.py` |
