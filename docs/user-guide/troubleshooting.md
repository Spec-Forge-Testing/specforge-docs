# Troubleshooting

Common problems, what causes them, and how to fix them. Terms in this page are defined in the
[Glossary](glossary.md) and the [Core Concepts](concepts.md) page.

!!! info "Which CLI are you running?"
  The shipped `specforge-cli` client uses the operations documented in
  [Spec Forge CLI](specforge-cli.md): `diagnose`, `list_runs`, `get_run`,
  `prune_runs`, `apply_prune_plan`, `--execution` and `--identities-path`.
  The older commands in the sections below (`doctor`, `history`, `inspect`,
  `prune`, `--mode` and `--identities`) belong to the core's built-in REPL,
  documented in the [Core REPL Reference](cli-reference.md).

For problems specific to the shipped client, first check the core startup
command and timeout (`SPECFORGE_CORE_COMMAND` and
`SPECFORGE_STARTUP_TIMEOUT`), then run the operation with `--json-output` to
separate the result from terminal rendering.

!!! tip "Where to look next"
  This page explains symptoms from a user's point of view. For the complete operation catalog,
  parameter types and protocol behavior, see the [protocol operation reference](../modules/core/protocol/operations.md).
  For implementation details, use the [Core module reference](../modules/core/index.md); for
  historical design decisions, use its [decision records](../modules/core/adr/index.md).

## The environment is not ready

**Symptom.** `doctor` reports a check as *critical* or a *warning*.

**Cause.** A pipeline component is missing or misconfigured — a library not installed, the LLM
not set up, the test runtime absent.

**Fix.** Run `doctor --fix`. It shows the install plan, asks for confirmation (or pass `--yes`),
runs only the catalog's own install commands, and re-checks. Items it cannot install
automatically are shown so you can resolve them by hand.

## `fuzz` refuses: the engine is not installed

**Symptom.** `fuzz` answers *"Fuzzing requires the 'contract-assembly' and 'specforge-engine'
libraries"* and does nothing.

**Cause.** The fuzzing engine is an optional dependency and is not installed in this
environment.

**Fix.** Install it — `pip install -e lib/contract_assembly -e lib/specforge_engine` — or run
`doctor --fix`, which does the same.

## "History unavailable: storage engine not installed"

**Symptom.** `history`, `inspect`, `replay`, `compare` or `prune` report the storage engine is
not installed; a `fuzz` run warns *"Run not saved: storage engine unavailable"* but still
prints its findings.

**Cause.** The storage library is optional and is not installed, so runs cannot be saved or
browsed. Fuzzing itself still works.

**Fix.** Install the storage engine (see `doctor`), then re-run.

## A library is installed but `doctor` says it needs a restart

**Symptom.** `doctor` reports a component as *"{library} is installed, but this process started
without it"* and asks you to restart, even though the library is now on disk.

**Cause.** Each optional library is imported once per process. A library installed while Spec
Forge was already running is not picked up until the process restarts, so `doctor` reports it as
present-but-not-loaded — as blocking as missing.

**Fix.** Restart Spec Forge to load it. See how the
[dependency gateways and the doctor](../modules/core/index.md#dependency-gateways-and-the-doctor)
tell this state apart from a clean install.

## A library is present but `doctor` reports it broken

**Symptom.** A library is installed, yet `doctor` reports it as missing and prints a reason that
is not a plain "not installed" — an import error message or an exception type.

**Cause.** A library that **raises while importing** counts as absent. Its gateway carries the
import failure's own reason: an `ImportError`'s message verbatim, or any other exception named by
its type. A broken install (a missing transitive dependency, an incompatible version) reads this
way.

**Fix.** Read the reason `doctor` prints and repair the install it names, then re-run `doctor`.
The [dependency gateways](../modules/core/index.md#dependency-gateways-and-the-doctor) are the
single owner of that answer per library.

## The target is down / connection refused

**Symptom.** A run stops early with *"Run aborted: the target stopped responding"*; the report
marks it `aborted` (truncation reason `target_down`) and says the remaining endpoints were skipped.

**Cause.** The live API at `--base-url` stopped answering while the run was exploring it. A
streak of failed requests does not end a run by itself: the engine's liveness probe sends up
to three `HEAD` requests to the base URL, a moment apart, and calls the target down only when
none of them gets an answer. Any answer, a `5xx` included, counts as alive. Each `HEAD` waits up to the request
timeout (`--timeout`, 10 seconds by default), and the pauses between them add 1.5 to 3.5
seconds, so against an API that hangs the check takes up to about 33 seconds at the defaults;
against a refused connection, a few seconds.

**Fix.** Confirm the API is running and reachable at the exact `--base-url` you passed, then
re-run. An aborted run is saved, so you can inspect what it reached before it was cut.

## "--latency-sla-ms only applies to --mode performance"

**Symptom.** `fuzz` refuses with that message.

**Cause.** The latency threshold is a performance-mode oracle; it means nothing in the other
modes.

**Fix.** Add `--mode performance`, or drop `--latency-sla-ms`.

## An endpoint is excluded for an unsupported schema construct

**Symptom.** The run's coverage lists an endpoint as `excluded` with a reason that starts
`unsupported schema construct in ...` (the location — a parameter, the request body, the declared
responses — and what was rejected), and the run goes on without it. A spec where *no* endpoint
can be compiled stops instead with *"No Compilable Endpoints"*.

**Cause.** That endpoint's schema uses a construct the engine cannot yet generate inputs or
oracles for, such as a Swagger 2 `type: file` inside a response schema.

**Fix.** Fix the schema if the construct is a spec error, or leave the endpoint out: it is already
excluded with its reason, and `--endpoint`/`--method` narrow the run further when you want to.

## `--mode auth` stops: no identity holds the required role

**Symptom.** An auth run stops before sending anything, with an *Execution Engine Error* panel
reading *"&lt;endpoint&gt;: role_only access needs an identity declaring role 'admin', but this
run declares [...]"*.

**Cause.** A contract restricts that endpoint to a role, and none of the identities in the
`--identities` file declares exactly that role. Roles are compared as exact, case-sensitive
strings: `Admin` does not satisfy `admin`, and an identity with no `role` satisfies nothing.
Running anyway would send the endpoint's legitimate callers as intruders and report a correctly
guarded endpoint as broken, so the run refuses instead.

**Fix.** Add an identity whose `role` is the required one, spelled exactly as the error quotes
it, with that user's credentials — or correct the spelling of an existing one. Write `role`
above `[identities.headers]`; below it, the key becomes a header. The list at the end of the
message shows the roles the file did declare.

## The identities file is refused: a tenant on only some identities

**Symptom.** A run stops before sending anything with `IDENTITIES_INVALID` (in the core REPL,
an *Invalid Identities File* panel), whose reason reads *"Declare a tenant, or all_tenants = true,
on every identity with valid credentials in &lt;file&gt;, or neither on any; missing on:
&lt;labels&gt;"*.

**Cause.** Some identities declare a `tenant` (or `all_tenants`) and others that send valid
credentials declare neither. With tenants, `--mode auth` crosses an owner's resource only between
tenants; an identity whose tenant is unknown could belong to the owner's organization, so a
success under it would prove nothing.

**Fix.** Add a `tenant` to every identity the message lists, above `[identities.headers]`, or
`all_tenants = true` to one that legitimately acts in every tenant (a platform operator), or
remove `tenant` and `all_tenants` from every identity. An anonymous entry (no headers) and one
declared `credential = "invalid"` need neither. An identity may not declare both `tenant` and
`all_tenants`.

## A run is refused: the target rejected an identity { #identity-rejected }

**Symptom.** A run stops before sending anything with `IDENTITY_REJECTED`: *"The target
rejected identity 'alice' (credential_refused): GET /me answered 401."* A run with a producer
stops before producing any contract, so no inference is paid for.

**Cause.** Before the run, every identity is checked on a request its credential must pass
([Identities and sessions](identities-and-sessions.md#check)). The cause in parentheses says
what failed:

| Cause | What happened |
| --- | --- |
| `credential_refused` | Every request tried answered `401`: the token in `[identities.headers]` is expired, revoked or for another environment. |
| `login_refused` | The identity's `login` answered other than `2xx`: wrong password, wrong path, or a body the login does not accept. |
| `login_token_missing` | The login answered `2xx`, but `token_at` (or `token_cookie`) does not point at a non-empty text in its answer. |
| `login_unanswered` | The login got no answer: check the base URL and the login's `path`. |

**Fix.** Replace the identity's token, or declare a `login` so the run fetches a fresh one each
time. For a login, send its request by hand with the same body and read where its answer
carries the token.

A `replay` logs its identities in first too, and a login the target refuses there stops the
replay with the same error and one of the three `login_*` causes, before anything is re-sent.

## A run is cut short: `credentials_lost` { #credentials-lost }

**Symptom.** The run ends `truncated` with the reason `credentials_lost`, its signal `degraded`
with `identities_retired`, and a client shows a `credential_lost` event naming an identity and
the operation it happened after.

**Cause.** Mid-run, the target stopped accepting the identities' credentials, even on the
request each one had passed, and no identity could log in again. Most often a fuzzed logout,
token revocation or password change ended the session. The report's **Identities** table names
the suspect operation for each retired identity. Your API may be perfectly healthy.

**Fix.** Either let the identity renew itself by declaring a `login`, or tell the run about the
operation: in `specforge.toml`, `[sessions]` `operations = { "POST /auth/logout" = "last" }`
runs it after everything else, and `"skip"` never sends it
([Operations that end a session](identities-and-sessions.md#session-endings)). When the suspect
is already `marked`, the run knew and ran it last, and a login is what keeps the identity.

An identity with a fixed token in `[identities.headers]` cannot be renewed: the first operation
of the final round that ends its session retires it. A `stateless` run gives each operation
of that round to one such identity, in turn, and hands an operation that only refuses its
identity to the next one; with more operations than identities, or in another mode, the rest
of that round may go unexplored, which the run reports as `credentials_lost` and
`endpoints_unreached`. The run's
remedy for `identities_retired` says it: *"Declare how each retired identity logs in so the run
renews its session, or mark the operation the run suspects of ending it so it runs last, then
run again."* A declared `login` lets the run log the identity in again and explore that round.
What the run found anonymously or under a live identity is still confirmed; only what a
retired identity found stays `unverified`.

## Endpoints that never succeeded { #endpoints-never-succeeded }

**Symptom.** The run summary says *"&lt;N&gt; answered every request with an error, never a 2xx or
3xx"* and lists them as `Never succeeded:`; the HTML report has an **Endpoints that never
succeeded** section, and `report.json` lists them in `coverage.endpoints_never_succeeded`. The
run's signal is not degraded by it.

**Cause.** An endpoint got ten responses or more and not one was a `2xx` or a `3xx`: the target
refused everything the run sent there, so nothing past that refusal was verified. A `DELETE`
or a `GET /items/{id}` whose ids never exist is the usual case. An `auth` or `resilience` run,
which sends requests meant to be refused, never lists one.

**Fix.** Give those endpoints data the target accepts: resources that exist (a producer whose
contracts link the operation to the one that creates them, or a `stateful` run), and identities
allowed to call them.

## An endpoint is reported unresponsive { #endpoint-unresponsive }

**Symptom.** A `stateless` run reports an *Endpoint unresponsive* finding
(`unresponsive_endpoint`, high severity): *"GET /reports did not answer the simplest request
its contract allows within 10000 ms, sent three times while the API kept answering."* The run ends
`truncated` with the reason `endpoint_unresponsive`, and the other endpoints were explored.

**Cause.** That endpoint timed out on a streak of requests, then on its simplest valid request,
and twice more on that request, after the run waited one and then two request timeouts for the
API to finish what it had been sent, while the API kept answering its liveness probe
([Endpoints that never answer](../modules/specforge-engine/unresponsive-endpoints.md)). Usual
causes: a lock or a transaction never released, a call to a dependency that never returns, a
query that scans a whole table.

**Fix.** Call the endpoint by hand with the request the finding shows. If it answers, but
slower than `--timeout`, raise the timeout and run again; a finding left `flaky` means the
endpoint answered when the run re-sent it. If it hangs, it is the defect the finding names.

## `replay` refuses: credentials or target missing

**Symptom.** `replay` refuses over missing identities or a base-URL problem.

**Cause.** A replayable recipe keeps an identity's *label* but never its credentials, and keeps
the target's host but never any `user:pass@` it carried. If the original run used identities
or embedded credentials, a replay needs them supplied again.

**Fix.** Re-supply the identities with `--identities <file>.toml` (point it at the same file the
run was recorded under) and, if the recorded target carried credentials, pass them with
`--base-url`. A replay cannot be pointed at a different host than it was recorded against.

## `prune` will not delete without confirmation

**Symptom.** `prune` prints a plan but deletes nothing, or refuses because there is no terminal
to confirm in.

**Cause.** `prune` never deletes silently: a plan that removes anything asks first.

**Fix.** Review the plan, then pass `--yes` to approve it. Deleting an analysis's recorded
trace additionally requires `--include-traces` — `--yes` alone never removes a trace.

## The LLM is not configured

**Symptom.** A run with the inference producer fails with `CONTRACT_PRODUCER_FAILED` before it
starts: `fuzz` answers it before its `started` event, and `run_pipeline` fails its `inference`
stage with it. The error's `data.source` is `inference engine` and `data.detail` names what is
missing, such as *"LLM_MODEL is required"* or *"LLM provider credentials missing: &lt;model&gt; needs
&lt;key&gt;"*. `estimate_inference` refuses with the same code. The doctor flags the *LLM env
file*, *LLM model* or *LLM credentials* check as a warning.

**Cause.** One of these:

- the LLM packages (`lib/llm`, `lib/semantic_inference`) are not installed;
- no model is set: neither `LLM_MODEL` nor `llm.primary_model` in `specforge.toml`;
- a model of the chain (`LLM_MODEL` or one of `LLM_FALLBACK_MODELS`) has no key for its provider.
  Every model of the chain needs one, not only the first.

No model is called and nothing is spent: the configuration is checked when the producer is
built.

**Fix.** Configure a model and a key for every model of its chain, as described in
[LLM Providers](llm-providers.md), then run the doctor again: its credential check names each
model that still lacks a key. Fuzzing straight from the spec does not need an LLM; only the
inference producer does.

## An endpoint's code cannot be read: `UNSUPPORTED_LANGUAGE`

**Symptom.** Static analysis of an endpoint fails with `UNSUPPORTED_LANGUAGE` (an
`endpoint_failed` event in `analyze_endpoints`), and with the inference producer the endpoint
cannot be traced, so it runs from its schema alone; `estimate_inference` lists it under
`untraced`.

**Cause.** The handler is written in a language whose grammar is not installed. Python,
JavaScript, TypeScript and Go are always available; Java, C#, Ruby, PHP, Rust, Kotlin and Swift
come with the `golden-path` extra of `lib/core_ast`. A file in any other language is outside what
static analysis reads.

**Fix.** Install the extra and restart Spec Forge:

```bash
pip install -e "lib/core_ast[golden-path]"
```

The [Docker image](docker.md#the-core-image) already includes it. With the grammar installed,
finding the controller still depends on the framework. Measured on four endpoints of the same
sample API in each stack, Ruby on Rails resolved all four, Java on Spring one and C# on ASP.NET
two; the others fail with `CONTROLLER_NOT_FOUND` and run schema-only under the inference
producer.

## Windows and CI notes

- **CI / non-interactive shells.** Set `SPECFORGE_SYSTEM_COMMANDS=0` to disable the `!`
  shell-escape when running Spec Forge unattended. See [Environment Variables](environment.md).
- **Git Bash mangles paths.** In Git Bash, an argument like `--endpoint /users` is rewritten to
  a Windows path. Prefix the command with `MSYS_NO_PATHCONV=1` to pass it through unchanged.
