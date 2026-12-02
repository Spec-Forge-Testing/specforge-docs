# Core Concepts

This page explains, in plain terms, what Spec Forge does and the words it uses. If a
term is new, it is defined the first time it appears and collected in the
[Glossary](glossary.md).

## Property-based testing in two paragraphs

Most tests check one example: send *this* request, expect *that* answer. **Property-based
testing** turns that around. Instead of writing examples by hand, you describe the *shape*
of a valid input — "a string between 1 and 40 characters", "a positive integer", "an object
with these fields" — and the tool generates many inputs that fit the description, hundreds
of them, including the awkward ones a human rarely thinks to try (empty strings, huge
numbers, missing fields, unexpected types).

For every generated input, the tool checks a **rule that must always hold** — a *property*.
For an API, the rules come free from its contract: a valid request must not cause a
`500 Server Error`, the response must match the declared schema, an undeclared status code
is a bug. When one input breaks a rule, Spec Forge does not just report it — it **shrinks**
it, repeatedly simplifying the failing input until it finds the smallest one that still
fails. A minimal reproducer ("the field `age` set to `-1`") is far easier to act on than the
random 4-KB blob that first tripped the bug.

## What Spec Forge does

You give Spec Forge two things: your API's **OpenAPI spec** (the machine-readable
description of its endpoints, requests and responses) and, optionally, the API's **source
code**. It reads both, works out what each endpoint is supposed to do, generates a stream of
requests against a running copy of your API, and reports the requests that broke a rule.

```mermaid
flowchart LR
    A[your OpenAPI spec] --> C[read the contract]
    B[your source code] --> D[read the code]
    C --> E[infer business rules<br/>LLM, optional]
    D --> E
    C --> F[merge into one contract]
    E --> F
    F --> G[generate and send requests]
    G --> H[findings, saved and replayable]
```

The source-code and LLM steps are optional. With the spec alone, Spec Forge already fuzzes
every endpoint straight from the schema. Reading the code and inferring business rules (with
a large language model) adds rules the schema cannot express — "you cannot delete an article
you do not own" — so the fuzzer can find deeper, logic-level bugs.

For the module boundaries and the technical data flowing between them, see
[Architecture overview](../architecture/overview.md). This guide explains the
product concepts; the architecture section is the reference for implementation
relationships and internal DTOs.

## The workflow

Spec Forge is an interactive shell (a **REPL**: you type a command, it answers, you type the
next). In typical use, you run these commands in order:

```mermaid
flowchart TD
    doctor[doctor<br/>check the environment] --> init[init<br/>create the workspace]
    init --> ce[contract-assembly<br/>validate / analyze the spec]
    ce --> tr[trace / ast-extract<br/>optional: needs source code]
    tr --> fuzz[fuzz<br/>generate and send requests]
    ce --> fuzz
    fuzz --> hist[history · inspect · replay · compare · prune<br/>review and reuse saved runs]
```

- **`doctor`** checks that every piece Spec Forge needs is installed, and `doctor --fix`
  installs what is missing.
- **`init`** creates the local workspace (a `.specforge` folder and a config file).
- **`contract-assembly`** validates your spec (`--validate`) or analyzes it (`--analyze`).
- **`trace`** and **`ast-extract`** read the API's source to locate an endpoint's handler and
  the code it depends on. Both are optional and both need the source checked out.
- **`fuzz`** does the real work: it compiles test-case generators from the spec, sends
  requests to the live API, and reports what broke.
- **`history`**, **`inspect`**, **`replay`**, **`compare`** and **`prune`** work with runs
  already saved (see below).

See the [Core REPL Reference](cli-reference.md) for the core's internal commands and flags.

## What gets saved

Every `fuzz` run is saved, so you can review it later, reproduce it exactly, or compare it to
another. Saved data is organized in three levels:

```mermaid
flowchart TD
    P[project<br/>the API / repository you are testing] --> A[analysis<br/>a replayable recipe]
    A --> R1[run<br/>one execution]
    A --> R2[run<br/>another execution]
    R1 --> Art[artifacts<br/>reports + the recorded trace]
```

- A **project** is the API or repository you are testing.
- An **analysis** is a *replayable recipe*: the contracts Spec Forge resolved plus the
  ordered **trace** — the exact list of requests a run sent — needed to reproduce it.
- A **run** is one execution of that recipe. The first run generates and records the trace; a
  **replay** re-sends that recorded trace verbatim.
- **Artifacts** are the files a run leaves on disk: its reports and the trace file.

When a run infers contracts with an LLM, two more things are kept:

- The **contract cache**: every inferred contract, stored apart from any run, keyed by
  everything that shaped its prompt. A later run on the same code and spec reuses it instead
  of calling the model again; changing the code, the spec or the prompt infers it afresh.
- The run's **inference cost**: what its inferences were estimated to cost before it ran and
  what they really cost, in tokens and US dollars, with how many contracts the cache answered
  and how long producing them took. The [run report](reports.md#the-reportjson-schema) shows
  them.

Reproducibility here is by *record and replay*, not by a random seed: the original run writes
down every request it sent, and reproducing means re-sending that exact list.

## What a finding is, and how the counters relate

A **finding** is a single request (or, in stateful mode, a sequence) that broke a rule. Not
every finding is a distinct bug, so the `fuzz` report walks the findings through a funnel and
reports a counter at each stage:

```mermaid
flowchart TD
    RAW[violations seen<br/>Raw findings] --> CONF[confirmed after shrinking<br/>Confirmed]
    RAW --> COLL[collapsed into a confirmed one<br/>Collapsed]
    RAW --> FLAKY[could not be reproduced<br/>Flaky]
    RAW --> UNV[unverified, never shrunk<br/>Unverified]
    CONF --> UNIQ[unique crashes after de-duplication<br/>Unique crashes]
```

| Counter | Meaning |
| --- | --- |
| **Requests** | How many requests the run sent. |
| **Shrink requests** | Extra requests spent shrinking failures to their minimal form (not counted in Requests). |
| **Raw findings** | Every rule violation seen while exploring. |
| **Confirmed** | Findings that still failed after shrinking — one per distinct symptom. A finding a mode does not shrink counts as confirmed once observed: a `performance` latency finding or crash, an `auth` access breach or crash, and a `resilience` finding once its resent attack got it back every time. A `performance` finding judged against the contract is shrunk as in `stateless`, and an `auth` one is unverified. |
| **Collapsed** | Findings with the same symptom as a confirmed one, so not shrunk again. |
| **Unverified** | Findings the run collected but never got to shrink (it was cut short first), or whose control request got no answer. |
| **Flaky** | Findings that could not be reproduced on a second try. |
| **Unique crashes** | Distinct bugs left after removing duplicates — the number that matters. |
| **LLM suspicions** | Findings confirmed exactly like a crash, but against a rule only the model assumed: listed apart, never counted as crashes. |

Some findings are also checked against a **control request**: the same request
without the value suspected of causing them, or, for a rejection that names no
field, the same request with fresh values, sent twice. When the control shows the
finding is not a defect, the finding is **refuted**: counted apart
(`findings_refuted` in the [report](reports.md)) and listed with that control,
never as a defect. A server error under the `resilience` mode is checked by
resending its attack instead, and is flaky unless it comes back every time.

The bottom line of any run is its **unique crashes**: the count of genuinely distinct
defects, after everything else has been de-duplicated away. A **crash** is a
confirmed finding — one the run reproduced.

With a contract producer, a finding can also break a rule nothing you wrote
states: one the model assumed from what a field means. Such a finding is an **LLM
suspicion**. It is reproduced and checked like a crash, but listed apart and never
counted as one, and it never degrades the run's signal: the server did what the
finding says, and only you can tell whether the API should hold that rule. Every
finding says what its rule rests on and where it is written; see
[Defects and LLM suspicions](findings-and-suspicions.md).

Findings that never reach that bar are still reported, as **unconfirmed
findings**: the flaky ones (seen but not reproduced), the unverified ones
(collected before the run could check them) and the refuted ones (shown by a
control request not to be defects). The `fuzz` report and
`inspect --run` list them in a table of their own, after the crashes, so a run
tells you what it saw as well as what it proved. They carry no reproducer, only
the finding's signature, how often it was seen and what its first occurrence
observed. Every finding, confirmed or not, says what kind of defect it is, how
serious, and what happened in one sentence (see the
[finding taxonomy](../modules/specforge-engine/findings.md)).

## The six ways to run

The `fuzz` command has five modes, chosen with `--mode`, plus the separate `replay` command:

- **`--mode stateless`** (the default) fuzzes each endpoint on its own, one request at a time,
  reusing the identifiers earlier responses returned so its requests address real resources.
- **`--mode stateful`** chains requests into sequences, surfacing bugs that only appear when
  operations run in a certain order. It keeps running new sequences, past each bug it
  reports, until one finds nothing new.
- **`--mode performance`** sustains load and, with `--latency-sla-ms`, fails any endpoint
  slower than the threshold you set. With `--concurrency-steps` it instead climbs a
  concurrency ladder — replaying each endpoint across increasing load levels — and flags any
  whose latency grows as the load grows.
- **`--mode resilience`** sends each endpoint its valid request, then 10 broken versions of it
  (cut bodies, lying lengths, deep nesting, a wrong content type) and 5 repeats of it. Any
  answer that is not a 5xx counts as handled; a server error is a finding, and so is a dropped
  connection on a request the server could read whole. A server error is resent before it is reported, so an endpoint that fails at random
  is reported flaky.
- **`--mode auth`** crosses the identities you declare against each endpoint's access policy
  and flags a caller that succeeds where the policy forbids it. An API whose contract
  declares no access policy gives it nothing to check.
- **`replay`** re-sends a saved run's recorded trace against the live API, to check whether a
  bug is still there.

## Identities

Many APIs need authentication, and the credentials never come from the spec. You supply them
in an **identities** file: a TOML file that declares named sets of request headers.

```toml
[[identities]]
label = "anonymous"

[[identities]]
label = "alice"
role = "account-owner"
[identities.headers]
Authorization = "Bearer alice-token"
```

Pass the file with `fuzz --identities identities.toml`. Requests are built and sent under each
identity you declare, so the fuzzer exercises the API as different users. Credentials live
only in this file — never in the OpenAPI spec, never invented by the LLM.

The optional `role` says which role the identity acts under, and it too comes only from this
file. `--mode auth` uses it to check endpoints restricted to a role: it sends the request as
every identity that lacks the role and flags any that succeeds. Keep `role` above
`[identities.headers]`, and spell it exactly as the endpoint requires it — roles are
case-sensitive and have no hierarchy.

The optional `tenant` names the organization an identity belongs to (`tenant = "acme"`, also
above `[identities.headers]`). When your identities declare one, `--mode auth` checks that a
resource only its owner may read stays inside the owner's organization: it re-sends the
owner's request as each identity of another tenant and flags any that succeeds, and it never
treats a colleague of the same tenant as an intruder. Declare a tenant on every identity with
valid credentials, or on none; a file that declares it only on some is refused. An account
that legitimately acts in every tenant, such as a platform operator, declares
`all_tenants = true` instead, and is never treated as another tenant.

The optional `attributes` list what the identity holds besides its role, such as a user flag
or a claim (`attributes = ["is_verified"]`). When an endpoint requires a role and an
attribute, `--mode auth` also sends the request as a holder of the role who lacks the
attribute, and flags it if it succeeds.

A credential is a session the run looks after. An identity may declare a `login` instead of a
fixed token, and the run logs it in itself. Before the first request it checks every
credential on a harmless request the credential must pass, and refuses the run when the target
rejects one. While it runs, a credential that starts drawing `401`s is checked again: renewed
by logging in again when the identity can, retired otherwise. Operations that end a session,
such as a logout, run after the others, or never when your `specforge.toml` says so. See
[Identities and sessions](identities-and-sessions.md).
