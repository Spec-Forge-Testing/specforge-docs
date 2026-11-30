# Core REPL Reference

This page documents the core's **built-in REPL** — the surface the team drives
the pipeline with: workspace setup, contract validation, static tracing,
LLM-ready context extraction and API fuzzing. Every command listed here is typed
at the REPL prompt; the two that also run straight from your shell (`specforge`,
`specforge init`) are called out under
[Commands run from your shell](#commands-run-from-your-shell). The same binary
also serves the protocol with `specforge --serve`.

!!! info "The shipped command-line tool is a separate client"
    The command-line tool that ships to users, `specforge-cli`, lives in its own
    repository: a thin JSON-RPC client that drives the core over stdio. Its user
    guide is [Spec Forge CLI](specforge-cli.md). The REPL documented here is the
    core's own testing surface and speaks the pipeline directly. See the
    [Core module](../modules/core/index.md) for the core and the protocol the
    shipped client uses.

!!! note
    New to the vocabulary? [Core Concepts](concepts.md) explains the workflow in plain words and the [Glossary](glossary.md) defines every term used below in one sentence.

## Running

```bash
specforge          # launch the interactive REPL
```

Inside the REPL, type `help` to list commands or `help <command>` for details —
any command invoked with `--help`/`-h` renders the same panel. Type `exit` (or
press `Ctrl-D`) to leave.

Flags with a value take it as the next word (`--project 1`, `--base-url
http://localhost:8000`); boolean flags take none. An unrecognized flag is ignored,
so a mistyped one silently does nothing — check the spelling here if a run behaves
unexpectedly.

## Commands

### Setup & Diagnostics

??? "`doctor` — environment & dependency diagnostics"

    ```text
    SpecForge ❯ doctor
    ```

    `doctor` checks that the local environment is ready to run the whole pipeline and
    prints a categorized report. For each check it shows a status, a detail and — when
    something is wrong — a concrete fix.

    It validates:

    - **Runtime** — the Python interpreter version and the CLI's own dependencies.
    - **Pipeline modules** — Contract Assembly, AST parser, LLM integration, execution
      engine, storage and the shared contracts, probed by import without executing them.
    - **Test runtime** — `pytest` / `pytest-cov`.
    - **LLM configuration** — the module-local `lib/semantic_inference/.env.local`,
      `LLM_MODEL`, and the provider credential the configured model needs (presence
      only — credential *values* are never read or shown).

    Findings are split into two levels:

    - **critical** (✖) — the interpreter, the CLI runtime, or a pipeline stage wired
      into a working command today (Contract Assembly, the AST parser, the execution
      engine). The environment is *not ready* while any critical check fails.
    - **warning** (⚠) — a not-yet-wired pipeline stage, the test runtime, or missing LLM
      configuration. These degrade a capability but don't block the CLI.

??? "`doctor --fix` — guided installation"

    ```text
    SpecForge ❯ doctor --fix          # plan, confirm, install, re-check
    SpecForge ❯ doctor --fix --yes    # skip the confirmation (CI / non-interactive)
    ```

    `--fix` installs the missing components. It runs **only** the catalog's install
    commands — never arbitrary input — as `python -m pip install -e <target>` in the
    **current interpreter**, ordered so the shared contracts land before the engines
    that import them. It is read-only until confirmation: it prints the plan, asks for
    approval (skipped by `--yes`), streams each install, then **re-runs the diagnosis**
    to show the resulting state. Manual fixes (the `.env.local` file, `LLM_MODEL`,
    credentials) are listed but never auto-applied. Honors `SPECFORGE_SYSTEM_COMMANDS`:
    when system commands are disabled, the plan is shown but nothing is executed.

    > Like the rest of the Rich UI, `doctor` emits status glyphs (✔ ⚠ ✖). On a
    > legacy Windows console these require a UTF-8 capable terminal; redirecting output
    > to a non-UTF-8 pipe can raise an encoding error (a pre-existing, app-wide trait of
    > the Rich presentation layer, not specific to this command).

??? "`init` — scaffold the local workspace"

    ```text
    SpecForge ❯ init
    ```

    `init` prepares the current directory to be a Spec Forge workspace. It creates
    the hidden `.specforge/` data directory (where the storage database and saved
    artifacts live) and writes a default `specforge.toml` you then point at your
    OpenAPI spec. It takes no flags.

    If a `specforge.toml` already exists, `init` asks before overwriting it and
    keeps your file if you decline; the data directory is only created when it is
    missing. It finishes by printing the next two steps: fill in the spec path, then
    validate it with `contract-assembly`.

    This command also runs straight from your shell as `specforge init` — see
    [Commands run from your shell](#commands-run-from-your-shell). Both forms do the
    same thing.

??? "Workspace navigation — `ls`, `cd`, `clear`, `help`, `exit`"

    The REPL keeps a **current working directory** — the same one `!` commands run
    in — so you can move around a repository without leaving the session. These
    built-ins do that and a few other housekeeping tasks:

    ```text
    SpecForge ❯ cd lib/contract_assembly   # move into a directory
    SpecForge ❯ cd                       # print the current directory, move nowhere
    SpecForge ❯ ls                       # list the current directory
    SpecForge ❯ ls docs                  # list a specific directory
    ```

    | Command | What it does |
    | :--- | :--- |
    | `ls [path]` | Lists the entries in `path` (the current directory by default), directories first and marked. |
    | `cd [path]` | Changes the working directory to `path`; with no argument, prints where you are. |
    | `clear` (alias `cls`) | Clears the screen and redraws the banner. |
    | `help [command]` | Lists every command, or shows one command's help panel. |
    | `exit` | Ends the session cleanly (so does `Ctrl-D`). |

    `cd` moves the whole process, so the working directory it sets is what `trace`,
    `ast-extract` and every `!` command see afterwards; relative paths you pass to
    other commands are resolved against it. A path that does not exist is reported as
    an error and the session keeps going.

??? "`!` — run system commands"

    ```text
    SpecForge ❯ !git status
    SpecForge ❯ !pytest -q
    ```

    Prefix any line with `!` to run it as a system command from the same session.
    The escape is **explicit on purpose**: a line without `!` is always resolved as
    an internal command (and a typo gets a fuzzy suggestion, never an accidental
    system call), so internal-vs-system resolution stays unambiguous.

    - **Streaming output.** `stdout` and `stderr` are shown live as the command
      runs, so long commands (`pytest`, `docker build`) show progress instead of
      going silent. `stderr` is visually differentiated and a non-zero exit code is
      reported clearly.
    - **Shared working directory.** Commands run in the REPL's current directory, so
      the internal `cd` and `!ls` / `!git` stay in sync.
    - **Never breaks the loop.** A missing executable, an unparsable line or a
      failing command are reported and the REPL keeps going. The child's stdin is
      closed, so an interactive program gets EOF instead of hanging the session.
    - **Disable in CI/CD.** Set `SPECFORGE_SYSTEM_COMMANDS=0` (or `false` / `no` /
      `off`) to turn the escape off in non-interactive environments.

    > Scope: the primary target is Linux/Docker (Windows is best-effort). v1 runs a
    > single program without a shell (no pipes, redirection or built-ins like `dir`)
    > and is not interactive (no `vim` / `rebase -i`); a PTY-backed executor for full
    > interactivity is a planned follow-up.

??? "`theme` — switch the UI color theme"

    ```text
    SpecForge ❯ theme          # list themes, marking the active one
    SpecForge ❯ theme mono     # switch at runtime
    ```

    Switching the theme re-skins **everything** — console output, the banner and the
    REPL prompt. Bundled themes: `default`, `mono`, `nord`, `dracula`, `solarized`,
    `matrix`; the theme can also be chosen at startup with `SPECFORGE_THEME=<name>`.
    An unknown name is refused, and the refusal lists the ones that exist.

### Contract & Static Analysis

??? "`contract-assembly` — validate or analyze an OpenAPI spec"

    ```text
    SpecForge ❯ contract-assembly --validate -f openapi.yaml
    SpecForge ❯ contract-assembly --analyze --file petstore.json
    ```

    `contract-assembly` reads an OpenAPI contract through the contract assembly module and tells
    you whether Spec Forge can work with it. Pick exactly one mode:

    - **`--validate`** — load the spec, report any **deviations** (parts the engine
      had to correct or could not fully honor), and close with a one-line verdict.
      A clean spec prints `Contract is valid! (OpenAPI 3.1.0)`; a spec with problems
      prints a warning that names how many deviations were found and which dialect
      (Swagger 2.0 / OpenAPI 3.x) it was read as.
    - **`--analyze`** — everything `--validate` does, plus a summary of the contract
      and a **table of every endpoint** the engine extracted (method, path and the
      operation it maps to).

    The spec file is given with `--file`/`-f`; you must supply one, plus exactly one
    mode, or the command refuses with a usage hint.
    If the contract assembly library is not installed it says so
    and points at `pip install -e lib/contract_assembly` — see
    [Installation](installation.md). This is the same validation the
    [Core REPL walkthrough](example-walkthrough.md) runs first, before any tracing or
    fuzzing.

??? "`trace` — static code tracing from an OpenAPI endpoint"

    ```text
    SpecForge > trace --contract openapi.yaml --project /path/to/project --operation-id create_user
    ```

    `trace` connects the OpenAPI contract with the source code of the project being tested. It reads the contract, selects one or more endpoints, locates the handler function in the target repository and asks `core_ast` to extract only the relevant AST context for that endpoint.

    The command prints:

    - **Endpoint** — the HTTP method and path found in the OpenAPI contract.
    - **Controller** — the source file where the endpoint handler was located.
    - **Target function** — the function extracted as the entry point for the endpoint.
    - **Trace mode** — whether the dependency trace was surgical, hybrid or fallback.
    - **Processed functions** — each file/function pair visited while resolving local calls and imports.
    - **Fallback / hybrid files** — extra files selected when the tracer cannot resolve enough dependencies surgically.

    `--operation-id` is the OpenAPI `operationId` of the endpoint. In many APIs this matches the handler function name, so it gives the AST locator a precise target:

    ```yaml
    paths:
      /users:
        post:
          operationId: create_user
    ```

    With that contract, `--operation-id create_user` means: "trace the `POST /users` endpoint whose OpenAPI operation is named `create_user`".

    If the contract has no `operationId`, use the endpoint coordinates instead:

    ```text
    SpecForge > trace -c openapi.yaml -p /path/to/project --path /users --method post
    ```

    Flags:

    | Flag | Meaning |
    | :--- | :--- |
    | `--contract`, `-c` | Path to the OpenAPI file. |
    | `--project`, `-p` | Path to the source repository being tested. |
    | `--operation-id` | The endpoint's OpenAPI `operationId`. |
    | `--path` | The endpoint path, when there is no `operationId`. |
    | `--method`, `-m` | The HTTP verb, paired with `--path`. |

??? "`ast-extract` — inspect the extracted code and the LLM context"

    ```text
    SpecForge ❯ ast-extract -c openapi.yaml -p /path/to/project --operation-id create_user --code
    ```

    Where `trace` reports *which* files and functions were visited, `ast-extract`
    shows the *actual content*: the function `core_ast` surgically extracts and the
    context that would be sent to the LLM. It accepts the same endpoint selectors as
    `trace` (`-c/--contract`, `-p/--project`, `--operation-id`, or `--path`/`--method`)
    plus three mode flags:

    - **`--code`** (default) — the extracted controller and each dependency function,
      syntax-highlighted with their real line numbers. Use it to verify the AST cut is
      correct.
    - **`--payload`** — the packaged context the inference engine would receive, parsed
      into sections (primary controller, dependencies, fallback files and any missing
      context) plus its estimated token count and a complete/partial flag.
    - **`--raw`** — the *literal* `system_context` XML the LLM actually receives,
      verbatim (the `<source_context>` block with its `<primary_controller>`,
      `<dependencies>` and `CDATA` sections), for auditing the exact prompt input.

    They can be combined (e.g. `--code --payload`, or `--payload --raw`). Even when the
    dependency trace degrades to *hybrid* or *fallback* mode, `--payload`/`--raw` still
    show the primary controller and the selected fallback files, so there is always
    something to inspect.

### Fuzzing

??? "`fuzz` — generate test cases from the schema and fuzz a live API"

    ```text
    SpecForge ❯ fuzz -f openapi.yaml --base-url http://localhost:8000
    SpecForge ❯ fuzz -f openapi.yaml --base-url http://localhost:8000 --mode stateful
    SpecForge ❯ fuzz -f openapi.yaml --base-url http://localhost:8000 --identities identities.toml
    SpecForge ❯ fuzz -f openapi.yaml --base-url http://localhost:8000 --strategy security --contracts contracts/
    SpecForge ❯ fuzz -f openapi.yaml --base-url http://localhost:8000 --producer inference --source-repo ../my-api
    ```

    `fuzz` runs the execution engine end to end **without the LLM or source analysis**:
    it parses the contract, compiles Hypothesis strategies straight from the schema,
    fuzzes the live API at `--base-url`, groups the failures by symptom and shrinks one
    representative per symptom to its minimal reproducer. The schema constraints alone
    (`type`, `minimum`, `enum`, `pattern`, …) are enough to surface `5xx` crashes and
    undeclared responses. Two levers widen that baseline: `--strategy` picks the
    strategy family the engine compiles, and a **contract producer** (`--producer`)
    enriches each endpoint with a contract fused on top of the schema — both
    described below.

    The command prints:

    - **Run summary** — the exploration requests, the requests shrinking sent apart
      from them, and the finding funnel: raw → confirmed (one representative per
      symptom, still failing after shrinking) → collapsed (same symptom as a
      confirmed one, never shrunk) → unverified (never attempted — the run was cut
      before shrinking started, or the strategy could not produce a candidate to
      try) → flaky → unique after de-duplication.
      `raw == confirmed + flaky + collapsed + unverified` always holds. A stateful
      run shrinks each finding inside the pass that found it rather than in a
      separate phase, so its report shows no collapsed or unverified findings; its
      shrink requests still appear once a finding was minimized.
    - **Category breakdown** — requests grouped by outcome, labeled in plain
      English: successful response, 4xx client error, 5xx server error, contract
      violation, request timed out, target unreachable, and `unsendable request
      (refused by the engine; never sent)` for values the engine refused to put
      on the wire — counted as requests, but they never reached the target.
    - **Crashes** — a summary line first, tallying the unique crashes by invariant
      and status (`33 unique crashes: 2 × 5xx server error (500), 28 × wrong
      Content-Type (401), …`), then one row per minimal reproducer, **most severe
      first**: 5xx server errors lead, the security findings come next, contract
      violations follow, and within an
      invariant the crash representing more raw findings comes first — the same
      order `report.json` sorts its defects, so the screen and the document never
      disagree. Each row: method, endpoint, phase, how many
      prior steps set it up (a dash for a single request), the violated invariant
      (a finding whose rule is declared appends the rule's id to its label — a
      semantic finding reads `business rule violated · <rule id>`, an
      input-validation one `invalid input accepted · <zone>.<field>` — while every
      other invariant shows just its label, since the rule id there would only
      repeat it; the security findings read `internal detail leaked`,
      `sensitive data exposed`, `attack payload reflected`, `privileged field
      assigned` and `input-induced timeout`, each followed by the field it names,
      `<zone>.<field>`, or `response.<key>` for an exposed key),
      the status code, how many raw findings the crash stands for (`Represents`;
      stateless runs only), the identity it was found under (`Identity`; only shown
      when at least one crash in the run recorded one) and the smallest failing
      payload.
    - **Unconfirmed findings** — a table after the crashes, listing every finding
      the run saw but never confirmed as a crash: its method, endpoint, phase,
      invariant (a business-rule, access-control or input-validation finding
      again appending the declared rule's id to its label, e.g. `business rule
      violated · <rule id>`), status (a dash when none was recorded), the identity it was found
      under (when any), its **State** (`flaky`, `unverified` or `refuted`) and how many times
      it was **Seen**. A flaky finding was seen but did not reproduce; an
      unverified one was collected before the run could check it; a refuted one
      reproduced, but a control request showed it is not a defect. The section is
      absent when a run confirmed everything it saw. These are the same findings
      `report.json` carries in `unconfirmed_findings` (see [Run report](reports.md)).
    - **Identities the budget could not reach** — a table, endpoint → labels,
      listing any declared identities whose share of an endpoint's example budget
      rounded to zero, so they were never exercised there. The section appears only
      when some identity went unfunded, and only in the modes that split budget by
      identity (`stateless`, `performance`) — with the default budgets it never
      fires. These are the same labels `report.json` carries per endpoint in
      `starved_identities` (see [Run report](reports.md)).
    - **Rules the run could not decide** — a table, endpoint → rules, listing the
      ids of any declared business rules the oracle evaluated at that endpoint but
      could never decide: a rule left undetermined on every response, because the
      field it names never came back or its declared type rules the comparison out
      (e.g. a numeric rule on a header declared `integer`). It is a diagnostic
      about the contract or the run's coverage, not a defect — the run's status and
      findings are unchanged. The section appears only when some rule stayed
      undecidable, and only in the modes that account for it (`stateless`,
      `performance`). These are the same ids `report.json` carries per endpoint in
      `undecided_rules` (see [Run report](reports.md)).

    A worked example, with the dense parts of the report annotated below it:

    ```text
    SpecForge ❯ fuzz -f openapi.yaml --base-url http://localhost:8000

    Run summary
      Requests: 1,204   Shrink requests: 340   Elapsed: 8.1s
      Raw: 20  Confirmed: 6  Collapsed: 12  Unverified: 0  Flaky: 2  Unique: 6

    Crashes — 6 unique crashes: 4 × 5xx server error (500), 2 × wrong Content-Type (401)
    ┌────────┬───────────────┬─────────┬─────────────┬──────────────────────┬────────┬────────────┬──────────┬─────────────────────┐
    │ Method │ Endpoint      │ Phase   │ Prior steps │ Invariant             │ Status │ Represents │ Identity │ Payload             │
    ├────────┼───────────────┼─────────┼─────────────┼──────────────────────┼────────┼────────────┼──────────┼─────────────────────┤
    │ POST   │ /transfer     │ invalid │ —           │ 5xx server error     │ 500    │ 9          │ alice    │ {"amount": -1}      │
    │ GET    │ /accounts/{id}│ invalid │ —           │ wrong Content-Type   │ 401    │ 3          │ —        │ id=99999999         │
    └────────┴───────────────┴─────────┴─────────────┴──────────────────────┴────────┴────────────┴──────────┴─────────────────────┘
    ```

    Reading it:

    - **Run summary** — `Raw == Confirmed + Flaky + Collapsed + Unverified` always
      (6 + 2 + 12 + 0 = 20 here): `Raw` is every finding the run saw before
      de-duplication, `Unique` (6) is what's left after it — a `Collapsed` finding
      shares its symptom with a `Confirmed` one, so it doesn't add to `Unique`.
      `Unique` is the number worth reading first.
    - **Phase** — which generation phase produced the request (`valid`, `boundary`,
      `invalid`, `attack` or `mutation`, depending on the strategy).
    - **Prior steps** — `—` for a stateless finding; a number for a stateful one,
      meaning "this many requests ran first to set up the state that triggered it"
      — the cue to open `inspect --crash <id>` for the full sequence.
    - **Represents** — how many of the 41 raw findings this one minimal reproducer
      stands for after shrinking; present only in stateless runs.
    - **Identity** — which declared `--identities` label the request was sent
      under (for a crash several identities hit, the one it was first observed
      under); a dash means no identity was recorded for that crash (e.g. the run
      had none declared).
    - **Payload** — the smallest input that still reproduces the crash, already
      shrunk; this is what you'd replay by hand to confirm it.

    A run the target's liveness probe found dead is cut **before** shrinking, so
    its findings were collected but never confirmed. The report never calls that a
    clean run: it shows the **Unverified** count instead of the usual "No crashes
    found" — the same distinction `inspect --run <id>` shows later.

    Narrow the run with `--endpoint <path>` and/or `--method <verb>`, and tune execution
    with `--timeout` / `--max-concurrency`. The target API must already be running;
    infrastructure failures (server down, timeout) are reported, never fatal.

    `fuzz` accounts for every endpoint the spec declares, not only the ones that
    ran — see *[Coverage and the run's signal](#coverage-and-the-runs-signal)*
    below. A selection that compiles nothing at all never runs: it fails with a
    **Nothing to Fuzz** panel naming every rejection, before a single request.

    `--identities <file>.toml` declares who the requests are sent as — a TOML list
    of labelled credential sets, any of them possibly anonymous (a label with no
    headers). An identity may also declare the `role` it acts under:

    ```toml
    [[identities]]
    label = "anonymous"

    [[identities]]
    label = "alice"
    role = "account-owner"
    [identities.headers]
    Authorization = "Bearer alice-token"

    [[identities]]
    label = "expired"
    credential = "invalid"
    [identities.headers]
    Authorization = "Bearer expired-token"
    ```

    Write `role` before `[identities.headers]`: any key after that line belongs to
    the headers table, so a `role` placed there would be sent as a header instead.
    A role is an exact, case-sensitive string, it cannot be empty, and an identity
    that declares none never satisfies an endpoint that requires a role. Only
    `--mode auth` reads it.

    An identity may also declare `attributes`, facts about the caller other than
    its role, such as a user flag or a claim, written above `[identities.headers]`
    too:

    ```toml
    [[identities]]
    label = "alice"
    role = "staff"
    attributes = ["is_verified", "billing"]
    [identities.headers]
    Authorization = "Bearer alice-token"
    ```

    Each name is read trimmed and lower-cased, without one leading `is_` or `has_`,
    so `is_verified`, `Is_Verified` and `verified` name the same attribute; a
    `role` is read as written. A name that is blank or only such a prefix, or two
    names that read the same, are refused (`IDENTITIES_INVALID`, naming the
    repeated ones). An endpoint whose `role_only` policy also requires attributes
    is met only by an identity holding one of its roles and declaring every one;
    a holder of the role lacking one is crossed, and its `2xx` is a finding under
    the rule `required_attribute`. A file without `attributes` loads as before. See
    [Execution modes](../modules/specforge-engine/execution-modes.md#required-attributes).

    An identity may also declare the `tenant` (organization) it belongs to, a
    non-empty string written, like `role`, above `[identities.headers]`:

    ```toml
    [[identities]]
    label = "alice"
    tenant = "acme"
    [identities.headers]
    Authorization = "Bearer alice-token"

    [[identities]]
    label = "bob"
    tenant = "globex"
    [identities.headers]
    Authorization = "Bearer bob-token"
    ```

    With tenants declared, `--mode auth` crosses an `owner_only` resource
    **between tenants**: the owner's resource is re-sent under every identity of
    another tenant, and never under one of the owner's own tenant, which may
    legitimately share it. A platform-wide account that legitimately acts in every
    tenant declares `all_tenants = true` instead of a `tenant`: it is never
    crossed as another tenant. A file declares a tenant, or `all_tenants`, on every
    identity that sends valid credentials, or neither on any: one that declares it
    only on some is refused with `Declare a tenant, or all_tenants = true, on every
    identity with valid credentials in <file>, or neither on any; missing on:
    <labels>`, and an identity declaring both is refused too. An anonymous entry
    (no headers) and an invalid one need neither. Without tenants, the cross is
    between identities, as described below.

    Tenants also let `--mode auth` probe an `authenticated` endpoint that acts on
    a resource the run creates: the first identity of one tenant creates it, and
    each identity of another tenant **with the same `role`** asks for it (only the
    first one on a write). A `2xx` is an access-control finding under the rule
    `tenant_isolation`. A read is **confirmed** when its answer names the
    resource, the same caller is refused (`403`, `404` or `410`) at another id, and
    the read, sent again, breaches again; the anonymous request or an invalid
    credential getting the same resource, or the same answer for another id,
    refutes it; anything else, and every write, is reported **unverified**, to
    review. Declare the same `role` on the identities you want crossed this way.
    See [Tenant isolation](../modules/specforge-engine/tenant-isolation.md).

    Instead of a fixed token, an identity may declare how it logs in, in an
    `[identities.login]` table; the run logs it in before its first request and
    again whenever its token dies mid-run:

    ```toml
    [[identities]]
    label = "alice"

    [identities.login]
    path = "/v1/auth/login"
    body = { email = "alice@acme.test", password = "alice-password" }
    token_at = "access_token"
    ```

    Before the first request every identity's credential is checked, and a run
    whose identity the target rejects is refused with `IDENTITY_REJECTED`. The
    keys, the check and what happens when a credential dies mid-run are on
    [Identities and sessions](identities-and-sessions.md).

    An entry may set `credential = "invalid"` (the default is `"valid"`) to carry a
    token the target **must reject** — expired, revoked or garbage. Only `--mode
    auth` sends requests under an invalid identity: on an `authenticated` endpoint
    it is crossed alongside the anonymous probe, and a `2xx` under it is an
    access-control finding naming that identity (two invalid identities that both
    succeed are two findings). Everywhere else — owner selection, role holders, the
    stateless and performance example budget, stateful session rotation — only the
    valid identities take part, and a run whose identities are all invalid stops
    before its first request. The credential headers are redacted like any other.

    Labels must be unique — they key findings, crash reports and replays. Each
    endpoint phase's example budget is split evenly across the declared identities
    (the remainder to the first ones, and one the budget cannot reach gets no
    share — it is reported under *Identities the budget could not reach* rather
    than dropped in silence), and a finding is shrunk under the identity that
    found it, never
    re-drawn. A stateful sequence draws one identity when it starts and keeps it
    for every step, since a sequence is a session. The same access-control symptom
    found under two identities is two findings, since who sent the request is the
    defect; any other symptom is one finding, whichever identities found it, and
    keeps the identity it was first observed under — which is what the crash
    tables' **Identity** column above shows. The label is persisted with the crash and the run's
    trace; the credentials never are (see below).

    `--mode` selects how the engine explores the endpoints: `stateless` (the
    default) fuzzes each operation alone; `stateful` chains requests into
    sequences; `performance` sustains load and, with `--latency-sla-ms <ms>`,
    enforces that threshold as a latency oracle; `resilience` sends a fixed battery
    of deliberately broken requests — including HTTP/1.1 framing anomalies laid on a
    raw socket that a normal HTTP client cannot emit (malformed chunking, a lied
    `Content-Length`, duplicate or oversized headers, a connection cut off
    mid-request) and repeated-request sequences — and flags an endpoint that answers
    `5xx`, or accepts the connection and drops it mid-response, instead of degrading
    gracefully (a timeout or a `4xx` counts as graceful, and so does a dropped
    connection on an oversized, slow or cut-off request, which a server may refuse
    that way). The battery goes out under the first valid `--identities` entry the
    endpoint's access admits, after one clean request to the same endpoint: if the
    clean request already fails, that failure is the finding and no attack is
    blamed for it. `auth` crosses the declared
    identities against each endpoint's access policy and flags a `2xx` a caller
    should not have obtained (a cross-identity or anonymous read of an owner's
    resource, a success without the required role, or with it but without a
    required attribute, on a role-restricted endpoint,
    an anonymous success on an authenticated endpoint, a success under an
    invalid credential on an authenticated endpoint, or, with tenants declared, a
    success of another tenant's identity on an authenticated resource). `auth` needs
    `--identities` and a contract producer — `--contracts <dir>` — whose contracts
    declare an `access` policy; an endpoint with no `access`, or a `public` one, is
    never sent, and the run needs at least one **valid** identity. On an
    `owner_only` endpoint the owner is the first valid identity declared; when
    the identities declare a `tenant`, only the identities of another tenant
    cross it, besides the anonymous request and any invalid identity. A
    `role_only` endpoint may admit several roles: it is sent under every identity
    that declares none of them, and once anonymously; it needs at least one
    identity declaring exactly one of them, or it is left unprobed with
    `required_role_unheld`; one that also requires attributes needs such an
    identity declaring every one, or it is left unprobed with
    `required_attribute_unheld`.
    `--latency-sla-ms` is refused with any other mode than `performance`.

    `--concurrency-steps <n,n,...>` turns a performance run into a **concurrency
    ladder**: instead of sustaining one load level, the engine replays each
    endpoint's valid phase once per step at that step's number of requests in
    flight, and flags an endpoint whose latency grows as the load grows. The steps
    are a comma-separated, strictly increasing progression (e.g. `1,4,8`); the
    first is the baseline every later step's p95 latency is compared against.
    `--degradation-tolerance <ratio>` sets how much slower a later step may be
    than its concurrency predicts before it counts as degraded: the baseline's p95
    scaled by the ratio of concurrencies, so with `0.25` a step at 8 over a
    baseline at 1 degrades above 10 times the baseline's p95 (the engine defaults
    it to `0.5` when omitted). A step that degrades is measured again, with the
    baseline, and is reported only if it degrades both times.
    `--degradation-tolerance` requires `--concurrency-steps`, and both apply only
    to `--mode performance`. `--max-concurrency` caps the ladder: a step above it
    is refused. A progression the engine rejects — fewer than two steps, or one
    that does not strictly increase — is reported as an **invalid concurrency
    ladder** error before any request is sent. A degraded step is reported under
    the invariant **latency grows under load**, with the concurrency step as its
    reproducer.

    ```text
    fuzz -f spec.yaml --base-url http://localhost:8000 --mode performance \
        --concurrency-steps 1,4,8 --degradation-tolerance 0.25
    ```

    `--mode stateful` switches to [stateful fuzzing](../modules/specforge-engine/execution-modes.md#stateful):
    requests are **chained into sequences** instead of each operation being fuzzed on
    its own, which surfaces order-dependent failures — a resource created, deleted,
    then read. `--endpoint`/`--method` still narrow the sequences to the matching
    operations, and the run is saved like any other. The data flow between
    requests — an id returned by one call feeding the next — is derived from the
    spec over the full declared endpoint list, not only the selected ones: native
    OpenAPI `links` first, then a conservative convention that pairs a `POST`/`PUT`
    on a collection with its immediate by-id sibling whenever a `2xx` body exposes
    an id-like field. That convention reads only the **top-level** properties of the
    response schema, so an enveloped response (`{"article": {"slug": ...}}`) needs a
    native `links` entry to get a deterministic capture. A stateful run is markedly
    slower than a stateless one. A stateful finding is reported by the step that failed; the **Prior
    steps** column says how many requests set it up, which is the cue to open
    `inspect --crash <id>` for the sequence. A transition the API answered with an
    unexpected status shows as `unexpected transition status`. The run is cut short
    and reported as `aborted` when the target stops answering, or when a state link —
    the declared hand-off from one request's response into the next request — cannot
    be honored; the engine's diagnosis is reported with it.

    `--strategy {default,security,conformance,smoke,exposure}` selects which
    **strategy** the engine compiles, orthogonally to `--mode`: `default` (the
    default) is schema-only — the `valid`, `boundary` and `invalid` phases;
    `security` adds the `attack` and `mutation` phases and widens generation toward
    adversarial values; `conformance` stays schema-only and also flags response
    fields the contract does not declare; `smoke` sends a short run of valid
    requests only; `exposure` writes the fields the contract marks read-only and
    probes mass assignment. The
    choices are the engine's own `Strategy` values, so a new strategy needs no
    second list here ([Strategies](../modules/specforge-engine/strategies.md)).

    A **safety guard** decides which endpoints a run may actually probe. By
    default the engine holds back any endpoint a producer's contract marks with a
    `risk` flag: `external_side_effects` is held out of **every** request-generating
    mode (`stateless`, `performance`, `resilience`, `auth`, `stateful`), and
    `write_operation` is held out of `performance` and `resilience` only. An
    endpoint nobody judged — no `risk`, or a `risk` that leaves `write_operation`
    out — whose method is not `GET`, `HEAD` or `OPTIONS` is held out of the same two
    modes as `assumed_write`, so a load run without a producer probes only the safe
    endpoints; `write_operation: false` lets one through. Replay is
    exempt — it re-sends a recorded trace, never a fresh probe. A held endpoint
    still appears in the run with zero requests, and the summary lists it under
    **Endpoints held back by the safety guard** (with the risk flag as the reason)
    and hints *"Re-run with --allow-side-effects to probe what a risk held back."*
    An operation your project asked to skip (`skip` under `[sessions]` `operations`
    in `specforge.toml`, see [Identities and sessions](identities-and-sessions.md#session-endings))
    is held in every mode as `skipped_by_project`, and the hint then reads *"Change the
    entry under sessions.operations of an operation the project skips to probe
    it."* `--allow-side-effects` lifts every other hold and probes every endpoint
    but those; the flag is stored with the run's
    recipe, so a `replay` or a re-run of a saved analysis inherits it. In `--mode
    auth`, holding back an endpoint that is the producer another endpoint's
    owner-only check needs fails the run with an `Access Link Error` that names the
    missing producer; `--allow-side-effects` is the way to let that run proceed.

    A **contract producer** supplies each selected endpoint's enriched
    `EndpointContract`, fused over its OpenAPI base with Contract Assembly's
    `fuse_contract` — the contract's invariants win on conflict, the base fills the
    gaps — and the result replaces the bare schema in the compile. `--producer
    {fixture,inference}` picks which producer supplies those contracts; omitting it
    (and `--contracts`) leaves every endpoint schema-only. An endpoint the chosen
    producer returns nothing for also stays schema-only. The two producers differ
    in where the contract comes from and in what happens when one cannot be
    produced.

    **`--producer fixture`** reads contracts an author already wrote to disk, from
    `--contracts <dir>`. It is the default whenever `--contracts` is given, so
    `--contracts contracts/` alone selects it. Every `*.json`
    file directly under the directory is one kernel `EndpointContract` — `method`,
    `path_url`, `parameters` and `body` as JSON Schema, plus the optional `risk`,
    `attack`, `transitions` and `semantic_properties` sections (see
    [Spec Forge Contracts](../modules/contracts/index.md)). Files are indexed by
    the `method`/`path_url` they declare, so the file name is a label and nothing
    more. `--producer fixture` requires `--contracts`.
    A trimmed fixture (the enrichment sections abbreviated to their shape):

    ```json
    {
      "method": "post",
      "path_url": "/articles",
      "body": {
        "type": "object",
        "required": ["article"],
        "properties": {
          "article": {
            "type": "object",
            "required": ["title", "body"],
            "properties": {
              "title": {"type": "string", "minLength": 1, "maxLength": 200},
              "body": {"type": "string", "minLength": 1}
            }
          }
        }
      },
      "risk": {"risk_score": 65, "criticality": "medium", "write_operation": true},
      "attack": {
        "focus_fields": ["body.article"],
        "field_hints": {"body.article.title": {"attack_profiles": ["xss", "sql_injection"]}}
      },
      "transitions": [
        {"bundle": "slug", "follow_up_method": "get", "follow_up_path": "/articles/{slug}",
         "target_field": "slug", "target_zone": "path", "trigger_statuses": [201]}
      ]
    }
    ```

    What each section becomes in the run: the enriched `parameters`/`body` shape
    the strategies. `risk` rides along and the engine reads it — `risk_score`
    orders and budgets the endpoints, and `write_operation`/`external_side_effects`
    decide whether the safety guard holds the endpoint back from a probing run
    (see `--allow-side-effects` above). `attack`'s endpoint-level fields ride along
    too. Each
    `field_hints["zone.field"]` entry promotes the
    addressed parameter or dotted body field to the engine's per-value hacker
    contract with the hint's payload families and toggles, **under `--strategy
    security` or `exposure` only** — the other strategies ignore the hints. Each `transitions` entry is
    attached to the endpoint's stateful state link, bound to the deterministic
    capture (from the spec's `links` or the sibling convention above) whose bundle
    name or captured field matches its `bundle`. `semantic_properties` are
    validated against the endpoint's declared fields and carried through to the
    engine, where a business rule broken by a 2xx response is reported as a
    finding.

    **`--producer inference`** infers a contract per endpoint from source instead
    of reading it from disk. For each selected endpoint it traces the endpoint's
    handler in `--source-repo <path>` (the repository root to analyze) with
    [Core AST](../modules/core-ast/index.md), then asks an inference engine for the
    endpoint's contract; the result is fused exactly like a fixture. `--producer
    inference` requires `--source-repo` and conflicts with `--contracts` — a run
    has one contract source, not two. The inference engine is an injected
    dependency behind a narrow seam, so the producer is exercised in tests against
    a substituted engine; running it against a live LLM is a matter of installing
    and configuring that backend.

    The inference backend is optional. It needs both Core AST (to trace the
    handler) and the inference engine to be importable; when either is absent,
    `--producer inference` refuses up front with an **Inference Engine Unavailable**
    panel naming the concrete import error, so an install that carries neither
    degrades cleanly instead of failing mid-run.

    The two producers differ in how a per-endpoint production failure is handled.
    The **fixture producer aborts the whole run**, before a single request: a path
    that is not a directory, a malformed or invalid file (the kernel rejects
    unknown keys), two files declaring the same endpoint, a contract served for an
    endpoint other than the one it declares, or a fusion Contract Assembly
    rejects all render a **Contract Producer Error** panel naming the file or
    endpoint and the reason (error code `fuzz_contract_producer` under
    `--json-output`) — a fixture the author wrote and got wrong is a mistake to
    fix, not to skip. The **inference producer soft-drops** instead: an endpoint
    whose handler cannot be traced, whose contract the engine cannot infer, or
    whose fusion is rejected is left **schema-only** and the run continues,
    recorded as a **producer exclusion** carrying the endpoint and the reason.

    Producer exclusions are surfaced everywhere the run is: under *Endpoints
    excluded by the contract producer* in the fuzz summary, in `inspect --run <id>`
    for the saved run, and in the run-report document (since schema 1.4) as
    `producer_exclusions` (see [Run report](reports.md)). They are persisted per
    run, so a schema-only endpoint is never silently dropped — the run always says
    which endpoints it could not enrich, and why.

    A contract that fuses but does not compile — a hint on a zone or field the
    endpoint does not declare, a `focus_fields` entry that names no declared field at its path
    under a strategy with an attack phase, a transition whose `bundle` matches no deterministic
    capture or more than one — follows the producer's own policy: under `drop` the
    endpoint keeps its schema alone and is listed in `producer_exclusions`; under
    `abort` the run stops with an **Unsupported Schema Construct** panel naming the
    endpoint and the offending entry. An endpoint whose *own* schema cannot be
    projected is never produced at all: it is excluded with its reason and the rest
    of the spec runs.

    The produced contracts are not persisted with the analysis: the run's trace is
    recorded and replayable as usual, but the enriched recipe itself is not stored.

    Every run is **saved by default** through the [storage engine](../modules/storage/index.md):
    a project → analysis → run hierarchy with metrics, per-endpoint stats, crash
    reports and the execution trace as a critical artifact, written in one atomic
    transaction — a mid-write failure rolls the whole run back. `--no-save` opts out;
    `--project` overrides the stored project name (default: the spec's `info.title`,
    falling back to the file stem). The report always renders before persisting, so a
    storage failure surfaces as a warning without losing the run's output, and a
    missing `storage` install degrades gracefully.

    The saved run is a **shareable reproducible recipe**, so no credential value is
    ever stored — not even redacted: the execution config keeps header *names* only,
    any `user:pass@` in the base URL is stripped, and the declared identities are
    dropped whole, labels aside — a crash keeps the label it was found under, the
    trace keeps the label each request was sent under, and a replay re-supplies the
    values from `--identities <file>.toml`. The run also records its outcome `status`
    (`completed`/`truncated`/`aborted`), the replay `fidelity` when it is one, and the
    engine version as provenance. The analysis records the execution mode it ran and,
    in `execution_options`, the effective options of that mode — a stateful run's
    budget (examples, steps per sequence and distinct bugs per sequence), a performance
    run's SLA and concurrency ladder, and so on for any mode that carries options.

### History, Replay & Comparison

??? "`history` — browse persisted projects, analyses and runs"

    ```text
    SpecForge ❯ history
    SpecForge ❯ history --project 1
    SpecForge ❯ history --analysis 3
    SpecForge ❯ history --analysis 3 --status truncated --since 2026-08-01 --limit 5
    ```

    Navigates everything the fuzzer has persisted, in the three levels the storage
    schema is built around: with no flags it lists every **project** (with its
    analysis count); `--project <id>` lists that project's **analyses** — the
    replayable recipes, each with its label, strategy, whether it was stateful,
    engine version, run count and an **Endpoints** column (`targeted/declared`, plus
    `(+N excl)` when the compiler excluded any — see *[Coverage and the run's
    signal](#coverage-and-the-runs-signal)*); `--analysis <id>` lists that
    analysis's **runs** in ordinal order.

    The run listing is where the model pays off: an **original** run (`●`) is
    visually distinct from a **replay** (`↺`), and a run whose counters would
    mislead if compared against another's carries a **not-comparable mark** with
    its reason (see the [comparability values](../modules/core/protocol/vocabularies.md#comparability)).

    `--status`, `--since <YYYY-MM-DD>` (UTC), `--endpoint <path>` ("runs that
    exercised this endpoint") and `--limit <n>` filter the run listing and require
    `--analysis`. Identifiers are always the numeric ids the previous level shows —
    project names are not unique, ids are.

    Filesystem paths in the tables (a project's repo path, an artifact's path)
    are clipped from the left to their tail (`…package/src/main.py`), so a deep
    path never wraps its row.

    Without the `storage` install the command warns and returns instead of failing.

??? "`inspect` — the full detail of one run, or of one crash"

    ```text
    SpecForge ❯ inspect --run 7
    SpecForge ❯ inspect --crash 12
    ```

    `--run <id>` renders one run in full: a **header** with its
    context (project, analysis, ordinal, origin, execution time, duration, status —
    plus, when the run was cut short, **why and where**, one of:

    | Reason | The run was cut short because |
    | --- | --- |
    | `infrastructure_abort` | The target stopped answering (connection refused, repeated timeouts). |
    | `target_down` | The liveness probe found the target dead before shrinking could start. |
    | `state_link_abort` | A stateful sequence's declared hand-off between requests could not be honored. |
    | `deadline_exceeded` | The endpoint's per-endpoint time budget (`--deadline-ms`) ran out. |

    — see [Run report](reports.md) and
    [Result vocabularies](../modules/core/protocol/vocabularies.md) for the full
    envelope these ride in — fidelity and the
    comparability mark); its declared-endpoint **coverage** and **signal** (see
    *[Coverage and the run's signal](#coverage-and-the-runs-signal)* — skipped for
    a replay); the **metrics** funnel (requests, raw → confirmed → unique
    → flaky → **Unverified** findings — never shrunk)
    with the per-phase and per-category breakdowns (category tokens labeled in
    plain English, as in the fuzz report); **per-endpoint stats** including
    the latency percentiles (p50/p95/max — a dash when the endpoint was never
    timed); every recorded **crash** — under the same per-invariant summary line
    and in the same severity-first order as the fuzz report, with its id, the
    same plain-English invariant
    labels the fuzz report uses, the identity it was found under (**Identity**;
    shown when at least one crash recorded one), and the **minimal payload that
    reproduces it**, so a saved run shows no less than the report printed when the
    fuzzing finished; every **unconfirmed finding** — a table after the crashes,
    with each finding's stored **ID**, method, path, phase, invariant, status,
    identity (when any), **State** (`flaky`, `unverified` or `refuted`) and how many times it
    was **Seen**; an **Identities the budget could not reach** table (endpoint →
    labels) when the run left any declared identity unfunded — the same
    `starved_identities` the fuzz report shows; a **Rules the run could not decide**
    table (method, path → rules), after the identities table, when the run left any
    declared rule undecidable — the same `undecided_rules` the fuzz report shows;
    and the run's **artifacts** — the
    execution trace plus the
    `report.json`/`report.html` pair every save now leaves (see
    [Run report](reports.md)).

    `--crash <id>` answers *what actually failed*, taking the id from either the
    crash table or the unconfirmed-findings table above — it accepts any finding
    id. For a **confirmed** crash it shows the request's **minimal payload** broken
    down by zone, its **sanitized headers**, the **identity it was found under**,
    and the **body the API responded with** — which is usually where the error
    message lives, and whose sensitive fields (`password`, `token`, `secret` and
    their kin) arrive already redacted as `***`; when the crash carries them, it
    also shows the **stack trace**
    and the **transition sequence**: the chain of requests that produced a stateful
    finding. Every crash also names the rule it broke: a business-rule or
    access-control crash shows a **Business rule** row reading `<id> —
    <description>`, the rule the contract declared; every other crash shows a
    **Rule** row spelling out the requirement the invariant enforces on its own.
    For a **flaky, unverified or refuted** finding there is no reproducer to show,
    so it renders a short detail instead — the state, how many times it was seen,
    the endpoint, the invariant, the status (or *not recorded*) and the identity —
    with no payload, headers or body. An id that matches no finding still errors as
    before. The two flags are mutually exclusive.

    A worked example:

    ```text
    SpecForge ❯ inspect --crash 12

    Crash #12 — POST /transfer — 5xx server error (500)
    Identity: alice

    Payload
      body.amount: -1

    Headers
      Authorization: Bearer ***

    Response body
      {"error": "InternalServerError", "trace_id": "..."}

    Business rule: BR-07 — transfer amount must be positive
    ```

    - **Identity** — the `--identities` label the request was sent under; absent
      when the run declared none.
    - **Payload** — broken down by zone (here, a `body` field); this is the
      minimal reproducer, already shrunk.
    - **Headers** — only the headers the request actually sent, with credential
      values already redacted to `***`.
    - **Response body** — what the API answered with; `password`/`token`/`secret`
      fields inside it are redacted the same way.
    - **Business rule / Rule** — a business-rule or access-control crash names the
      contract's own rule id and description (as here); any other invariant shows
      a **Rule** row instead, spelling out the requirement itself.

    Payload values keep the spelling they travelled the wire with (`null` and
    `true`, not Python's `None` and `True`), so anything copied out of the CLI is
    still valid JSON.

    Two rules keep the output readable no matter what the API returned:

    - An **empty response body is reported as such** — never as the `—` that
      means "no data recorded" everywhere else. An API answering `500` with no
      message is a different fact from a field that was never saved, and telling
      them apart is often the first clue.
    - **Long values never flood the terminal.** Each one is cut to a bounded
      length, and the block's footer says how many characters it is hiding, so a
      truncated body is never mistaken for a short one.

??? "`replay` — re-send an analysis's recorded trace against a live API"

    ```text
    SpecForge ❯ replay --analysis 3
    SpecForge ❯ replay --analysis 3 --no-save
    SpecForge ❯ replay --analysis 3 --no-preserve-timing
    SpecForge ❯ replay --analysis 3 --identities identities.toml
    SpecForge ❯ replay --analysis 3 --base-url https://user:pass@staging.example.com
    ```

    Re-sends the exact requests recorded in an analysis's execution trace —
    verbatim: no regeneration, no shrinking, no seed. The trace is the
    **analysis's recipe** (all of its runs share it), which is why the command
    takes an analysis id, not a run id; `inspect --run <id>` shows the analysis
    id in its header, and `history --project <id>` lists them.

    Every request that violated an invariant when recorded gets its own
    **verdict**:

    - **present** (✖) — the API answered with the same status, or a different
      one that still violates (a `500` turned `502` is still broken).
    - **possibly resolved** (✓) — the response changed cleanly *and* the replay
      ran with **exact** fidelity: every other request answered as recorded.
    - **inconclusive** (⚠) — the response changed, but the surrounding trace
      diverged (reduced fidelity), the request got no response at all, or the
      replay stopped before that request was re-sent.

    "Possibly resolved" is never "resolved", by design. A replay re-sends one
    recorded stimulus: a clean answer proves *this request* no longer triggers
    the defect, not that the defect's class is gone. And the negative claim
    needs a clean context — under **reduced fidelity** the environment
    observably changed, so a defect that stopped answering `500` is
    *inconclusive*, never resolved; the report states this explicitly.

    The verdict table shows **one row per distinct verdict** with its count
    (`×29`), in first-occurrence order: a defect recorded 29 times renders as
    one `POST /users/login invalid 500 → 500 present ×29` row instead of 29
    identical ones, and a mixed outcome (25 `present` + 4 `possibly resolved`
    for the same defect) stays two rows, never averaged. The grouping is
    presentation only — the saved document and `--json-output` keep one
    verdict per request.

    A replay **stops if the target goes down while it runs**. After a streak of
    infrastructure failures (timeouts, connection refusals) the command probes
    the target once; a dead target ends the replay `aborted`, a target that
    answers ends it `truncated`, and in both cases the remaining requests are not
    re-sent. The report header therefore shows a **Run status** row and a
    **Requests not replayed** count next to **Requests replayed**, and when any
    request was skipped it prints a notice that those requests were not re-sent and
    their defects are inconclusive. Every recorded defect past the point the replay
    stopped is ruled **inconclusive** — absence of evidence, not a clean bill.

    The command refuses recipes it cannot replay whole, **before sending a
    single request**: an empty trace, a missing or tampered trace artifact
    (content is hash-verified on read), a trace recorded under an identity label
    that `--identities <file>.toml` does not declare — the stored recipe keeps
    labels only, never credentials, so the check comes first — and, once every
    label resolves, traces that still need a credential header value no declared
    identity carries; stored recipes keep header *names* only, never values.
    Header values set for the whole run (`config.headers`) cannot be re-supplied
    yet — only an `--identities` file can. The same applies to a recorded URL's
    `user:pass@` userinfo, which the recipe keeps the host of but never the
    credential: a trace that needs it without one supplied is a **Missing URL
    Credentials** refusal, and a `--base-url <url>` that targets a different host
    than the one recorded is a **Target Mismatch** refusal — a replay cannot be
    pointed at a different host.

    `--identities <file>.toml` re-supplies the identities the run was recorded
    under, from the same file shape `fuzz` reads. A missing label surfaces as a
    **Missing Identities** panel naming every label the trace needs, before
    anything is sent. `--base-url <url>` re-supplies the recorded target's
    userinfo the same way — the recipe keeps its host but never a `user:pass@`
    it carried.

    `--save` (default on) appends the replay to the same analysis as a new run
    with the next ordinal, so `history --analysis <id>` shows original and
    replays side by side. `--no-preserve-timing` skips the recorded pacing
    between requests, which can change the outcome of timing-sensitive defects.

??? "`compare` — diff two runs' defects"

    ```text
    SpecForge ❯ compare --before 3 --after 7
    ```

    Pairs every defect from `--before <id>` and `--after <id>` by **symptom** —
    method, path, invariant, status code and, for an access-control defect only,
    the identity: the terms the engine dedups a single run's crashes on,
    deliberately without the last one, the minimal payload: shrinking runs again each time against a
    target that may have changed between the two runs, so a defect that never
    actually left can still shrink to a different reproducer. `compare` shows
    the payload alongside each defect as its counterexample instead, and flags
    a pairing whose two reproducers differ ("same symptom, different
    reproducer"). Phase is in neither key — the generator's intention, not a
    property of the defect — but the **Phase** column still shows each crash's
    own (the later side's, falling back to the earlier one).

    Each pairing gets one of four verdicts:

    - **new** — found only in `--after`.
    - **persisted** — found in both.
    - **possibly resolved** — found only in `--before`, on an endpoint
      `--after` exercised, and nothing taints the comparison.
    - **inconclusive** — found only in `--before`, but `--after` never
      exercised its endpoint, or a caveat taints `--after` or the pair itself
      (see the [comparison caveats](../modules/core/protocol/vocabularies.md#caveats)).
      Runs that exercised different endpoints carry `scope_differs`, which
      leaves the endpoints both runs exercised ruled as usual.

    A worked example:

    ```text
    SpecForge ❯ compare --before 3 --after 7

    ┌────────┬──────────────┬─────────┬───────────────────┬────────┬──────────┬─────────────────────┬──────────┐
    │ Method │ Endpoint     │ Phase   │ Invariant          │ Status │ Identity │ Verdict             │ Occ. b→a │
    ├────────┼──────────────┼─────────┼───────────────────┼────────┼──────────┼─────────────────────┼──────────┤
    │ POST   │ /transfer    │ invalid │ 5xx server error  │ 500    │ alice    │ persisted           │ 9 → 4    │
    │ GET    │ /accounts/{id}│ invalid│ wrong Content-Type │ 401    │ —        │ possibly resolved   │ 3 → 0    │
    │ POST   │ /transfer    │ attack  │ sql_injection      │ 500    │ bob      │ new                 │ 0 → 2    │
    └────────┴──────────────┴─────────┴───────────────────┴────────┴──────────┴─────────────────────┴──────────┘
    ```

    - **Method / Endpoint / Invariant / Status / Identity** — what a pairing is
      matched on, the identity only for an access-control defect: any other
      defect is the same defect whichever identity found it, and the column
      shows the identity each side observed it under. The minimal payload, the
      engine's last dedup term, is shown separately as each side's
      counterexample instead.
    - **Phase** — the later side's phase (`--after`), falling back to the
      earlier one when it only appears in `--before`; not part of the pairing key.
    - **Verdict** — `persisted` (both runs), `possibly resolved` (only
      `--before`, on an endpoint `--after` exercised, no caveat), `new` (only
      `--after`), or `inconclusive` (only `--before`, but its endpoint was not
      exercised or a caveat taints the comparison — see
      [comparison caveats](../modules/core/protocol/vocabularies.md#caveats)).
    - **Occ. b→a** — how many times this exact symptom was seen on each side;
      a count, never averaged into a single representative.

    A fresh appearance is never downgraded by a caveat — it is reported as
    **new** regardless — and the diff is never blocked by a caveat either: it
    is still produced, with every reason listed in a "Not directly comparable"
    panel. A defect seen more than once on either side shows its
    `before → after` occurrence count instead of silently collapsing to a
    single representative. The two runs can belong to the same analysis or to
    two different ones.

??? "`prune` — retain, compress and collect the artifact store"

    ```text
    SpecForge ❯ prune                                  # report the store; touch nothing
    SpecForge ❯ prune --compress                       # gzip what shrinks; never asks
    SpecForge ❯ prune --keep-last 2 --dry-run          # show the plan and stop
    SpecForge ❯ prune --keep-last 2                    # delete old run reports, after asking
    SpecForge ❯ prune --keep-last 2 --include-traces   # also old traces — the named consent
    SpecForge ❯ prune --collect-orphans                # sweep files no artifact row names
    ```

    `prune` is the only command that deletes anything, and it never acts
    without showing its plan first. Bare `prune` only reports the store:
    total size, artifacts by kind and by level, and any orphan files.

    Rules **protect**; what no rule protects is a candidate, and adding a
    rule can only ever save more, never condemn more:

    - `--keep-last <n>` protects the n most recent analyses of each project,
      with everything they produced.
    - `--older-than <YYYY-MM-DD>` protects every analysis created on or
      after that UTC date. An analysis with no date is always protected.
    - `--max-size-mb <n>` is a budget, not a rule: it deletes candidates
      oldest-first only until the store fits, and reports the shortfall when
      it cannot get there. It cannot be combined with `--compress` — the
      budget is computed on current sizes and cannot know what compression
      will save, so compress first, then prune with the budget.

    The consent ladder: compressing is free (`--compress` gzips any artifact
    it shrinks without changing its digest or its directory — a compressed
    trace still replays, still verified). Deleting regenerable run reports
    asks once, with the plan on screen; `--yes` skips the prompt. Deleting a
    recorded trace needs `--include-traces` **and** the confirmation — `--yes`
    alone never reaches one — and the prompt names every analysis that stops
    being replayable. A terminal that cannot answer is a no: without a TTY
    and without `--yes`, the plan is shown and nothing is applied. There is
    no default policy — `prune` with no flags deletes nothing, ever.

    History, metrics and crash reports are never touched — they live in the
    database, not the artifact store — and `history --project` shows a
    **Replayable** column derived from the trace's presence, so a consented
    trace deletion is visible the moment it happens.

### Debug

??? "`dummy_pass`, `dummy_fail` — UI demo commands"

    ```text
    SpecForge ❯ dummy_pass
    SpecForge ❯ dummy_fail
    ```

    Neither command touches the pipeline: `dummy_pass` runs two spinners and closes
    with a success message, `dummy_fail` runs one spinner and closes with a sample
    error panel. They exist to exercise the Rich UI (spinners, success/error
    rendering) during development, take no flags, and persist nothing.

## Commands run from your shell

Two commands run straight from your terminal, without entering the REPL:

| Shell command | What it does |
| :--- | :--- |
| `specforge` | Launches the interactive REPL. Everything above is typed at its prompt. |
| `specforge init` | Scaffolds the local workspace — identical to the REPL's `init` command. |

Running `specforge init` before a session is the usual way to prepare a fresh
directory; from then on you stay inside the REPL. Every other command in this
reference is a REPL command and has no `specforge <command>` form.

## Coverage and the run's signal

`fuzz` accounts for every endpoint the spec declares, not only the ones that ran.
Each falls into exactly one of three buckets: **targeted** (selected and
compiled), **excluded** (selected, but the compiler rejected it, and says why),
or **filtered** (never selected, by `--endpoint`/`--method`). A fourth
disposition, **reached by transition**, counts the endpoints the spec never
declared that a stateful transition reached; they are never part of the declared
count. The close line
names the partition — `Fuzzed 87 of 88 declared endpoint(s) (1 excluded)` — with
the excluded endpoints and their reasons listed under it, capped so a large
corpus doesn't flood the close. A selection that compiles nothing at all never
runs: it fails before a single request, as a **Nothing to Fuzz** panel naming
every rejection.

On top of the partition, a run earns a **signal**: `clean` unless something
degrades it, in which case `signal_causes` names why, in render order. The
vocabulary is closed:

| `signal_cause` | The run is degraded because |
| --- | --- |
| `no_responses` | No request reached the target at all — every attempt was an availability, timeout or unsendable-request failure. |
| `requests_unanswered` | An endpoint left at least three of its requests, and at least 5 % of them, with a timeout or an availability failure, so its evidence rests on the rest. |
| `credentials_refused` | A targeted endpoint that requires authentication got at least one response and every response was a `401` or `403` (a public endpoint, like a login, never counts): the credentials opened nothing there, so nothing behind its access check was verified. Its `requests_refused` counts them. An `auth` run, which sends credentials meant to be refused, never raises it. |
| `identities_retired` | An identity lost its credential mid-run and could not log in again, so the run sent nothing more under it and what it was left to verify went unverified ([Identities and sessions](identities-and-sessions.md#watch)). |
| `endpoints_excluded` | A declared endpoint was selected but the compiler rejected it. |
| `contracts_unproduced` | The producer left one or more endpoints without a contract, so they ran on their schema alone. |
| `withheld_by_safety_guard` | A targeted endpoint was held out of the run by the safety guard (a declared side effect, a write nobody judged, or an operation the project asked to skip). |
| `access_policy_undeclared` | A targeted endpoint drew no requests because its access policy was not declared, so the run could not tell what to probe. |
| `access_preconditions_unmet` | A targeted endpoint had an access policy the run could not cross: no producer, no role holder, no owner, or no resource it could create. |
| `stateful_endpoints_unsent` | A `stateful` run never sent a targeted endpoint: the value it consumes was never produced, or the exploration never drew it. Its `unprobed_reason` says which, and it does not count as unreached. |
| `run_cancelled` | The run was cancelled before it finished, so its evidence is partial. |
| `run_truncated` | The run was cut short before it exhausted its plan, even when every targeted endpoint received requests. |
| `endpoints_unreached` | A targeted endpoint never received a request for a reason the rows above do not cover. |
| `load_unjudged` | An endpoint's load profile judged no step: its baseline or every step was measured on no samples. |

`filtered` never degrades a run — narrowing the selection is the caller's own
choice, not a gap. A by-design public skip does not degrade a run either: it is
complete evidence, not a gap. A degraded run never closes as a plain success and
never claims "No crashes found"; an empty crash table says its evidence is
degraded instead, and the close line and every excluded endpoint print as
warnings.

An endpoint that got at least ten responses and not one `2xx` or `3xx` does not
degrade a run either, but the summary names it: *"&lt;N&gt; answered every request
with an error, never a 2xx or 3xx"*, a `Never succeeded:` line per endpoint, and
*"Check that those endpoints get data the target accepts, such as ids that exist
and identities allowed to call them, then run again."* The report carries them in
[`coverage.endpoints_never_succeeded`](../modules/core/protocol/vocabularies.md#endpoints-never-succeeded);
an `auth` or `resilience` run, which sends requests meant to be refused, lists
none.

`inspect --run <id>` shows the same partition and signal for a saved run,
between the header and the metrics — skipped for a replay, which never compiles
and so has neither. `history --project <id>` shows the partition too, as an
**Endpoints** column (`targeted/declared`, plus `(+N excl)` when any were
excluded) on each analysis row. `--json-output` carries the same facts in
`data.coverage` and `data.run.signal`/`data.run.signal_causes` — see
*[Machine-readable output](#machine-readable-output-json-output)* below.

## Machine-readable output (`--json-output`)

`fuzz`, `replay`, `inspect`, `history`, `compare` and `prune` all accept
`--json-output`, which replaces every panel with exactly one JSON object on
stdout. Every human-readable message — panels, spinners, warnings — is
written to stderr instead, so piping or redirecting a command's stdout
captures the document and nothing else.

The envelope is the same shape for every command and every outcome:

```json
{"schema_version": "1.13", "command": "fuzz", "status": "ok", "data": { ... }, "error": null, "warnings": []}
{"schema_version": "1.13", "command": "fuzz", "status": "error", "data": null, "error": {"code": "...", "message": "..."}, "warnings": []}
```

`status` is `ok` or `error`, never both, and every key is present regardless
of outcome — set to `null` or an empty list when unused — so a consumer can
always index into a known shape. `data` is the [run report](reports.md)
document for `fuzz`/`replay`/`inspect --run`, one finding's own shape for
`inspect --crash` — a defect for a confirmed id, an `unconfirmed_findings`
entry for a flaky or unverified one — the listed rows for `history`, and the comparison
document for `compare`, and the prune plan or outcome for `prune` (every
`prune` envelope carries an `applied` boolean; without `--yes` the plan is
emitted with `applied: false` and nothing is touched). A `fuzz` document's
`data.coverage` and `data.run.signal`/`data.run.signal_causes` carry the same
declared-endpoint partition and signal the terminal close shows (see
*[Coverage and the run's signal](#coverage-and-the-runs-signal)*); a replay's
document carries neither. A run whose fuzzing
or replay succeeded but whose save to storage failed still emits an `ok`
envelope carrying the full document (`run.id` left `null`), with the failure
riding along as a `warnings` entry rather than being lost. A degraded `fuzz`
run's `ok` envelope carries that signal the same way, as a `warnings` entry
(`degraded_signal`) naming the cause — alongside a save failure's, if there is
one.

One deliberate exception to "`error` means no `data`": a `prune` pass that
fails **after** its destructive phase emits `status: error` with `data`
still carrying `{"applied": true, "outcome": ...}`, so a consumer is never
left unable to tell "nothing happened" from "N artifacts are gone".

Full envelope shape, the `report.json`/`report.html` artifacts and the error
code registry are documented in [Run report](reports.md).

## Example workspace

Want to see every command against one consistent project? See the
[Core REPL walkthrough](example-walkthrough.md) — a self-contained Dummy Bank API
that exercises `trace`, `ast-extract` and `fuzz` end to end.
