# Glossary

Every term Spec Forge uses, in one sentence. Where a plain term has a precise engineering
name, that name follows in `code font`.

| Term | In one sentence |
| --- | --- |
| **OpenAPI spec** | The machine-readable description of your API — its endpoints, requests and responses — that Spec Forge reads first. |
| **Contract** | Everything Spec Forge knows an endpoint must obey: its schema from the spec, plus any inferred business rules, merged together. |
| **Endpoint** | One path in your API, such as `/articles`. |
| **Operation** | One HTTP method on an endpoint, such as `POST /articles`; the unit Spec Forge fuzzes. |
| **Property-based testing** | Generating many inputs from a description and checking a rule that must always hold, instead of writing examples by hand. |
| **Generator** | The thing that produces test inputs matching a schema (`strategy`, a Hypothesis strategy). |
| **Phase** | Which kind of input a request carries: `valid`, `boundary`, `invalid`, `attack`, `mutation`, `semantic` or — in a stateful run — `transition`. |
| **Invariant / rule** | A statement about the API that must always be true; a request that breaks it is a finding (`invariant`, the oracle). |
| **Finding** | A single request (or sequence) that broke a rule. |
| **Crash** | A confirmed finding: a distinct defect the run reproduced, left after shrinking and de-duplication. |
| **Shrinking / minimal reproducer** | Repeatedly simplifying a failing input to the smallest one that still fails. |
| **Flaky** | A finding that could not be reproduced on a second try. Reported as an unconfirmed finding, not a crash. |
| **Unverified** | A finding collected but never checked, because the run stopped first or its control request got no answer. Reported as an unconfirmed finding. |
| **Refuted** | A finding whose control request showed it is not a defect: sent without the suspicious input, it showed the same signal, or, for a rejection that names no field, fresh values were accepted once and rejected the same way when sent again, a conflict with stored state. Listed as an unconfirmed finding with its control, never as a crash. |
| **Control request** | A request sent beside a finding's minimal reproducer, without the value suspected of causing it, to check that value is the cause. |
| **LLM suspicion** | A finding that reproduced against a rule only the model assumed, not one your code or spec states: listed apart from crashes, never counted as a defect, never in the signal ([Defects and LLM suspicions](findings-and-suspicions.md)). |
| **Grounds** | What a rule a producer gives rests on: `stated`, with the quote found in your code or spec and where it is written, or `assumed` by the model. |
| **Seed case** | A whole request a producer offers to send as given, optionally with the outcome the server should give it (`expected_rejection`, `expected_acceptance`). |
| **Unconfirmed finding** | A finding the run saw but never confirmed as a crash — flaky, unverified or refuted. Carries its signature and what its first occurrence observed, but no reproducer. |
| **Category / severity** | What kind of defect a finding is (`crash`, `security`, `access`, `business_rule`, `contract_hygiene`, `performance`) and how serious (`critical` to `info`); fixed per invariant. |
| **Summary** | A finding's one-sentence account of what happened, built from what it observed. |
| **Unique crashes** | The count of genuinely distinct defects a run found — its bottom line. |
| **Identity** | A named set of request headers (credentials) requests can be sent under, optionally with the role it acts under, the attributes it holds besides that role, and the tenant (organization) it belongs to or `all_tenants` for one that acts in every tenant, declared in a TOML file. |
| **Login** | An identity's declared request that issues its credential (`[identities.login]`); the run sends it before the first request and again to renew a session that died. |
| **Witness** | The harmless request, such as `GET /me`, a run sends to tell whether an identity's credential still works: before the run, and after five `401`s in a row. |
| **Retired identity** | An identity whose credential the target stopped accepting mid-run and that could not log in again; the run sends nothing more under it. `credentials_lost` cuts a run once every identity is retired. |
| **Session ending** | An operation that ends the caller's session (a logout, a revocation, a password change); a run sends it last, or never (`skip` in `sessions.operations`). |
| **Execution mode** | How the fuzzer explores the API: `stateless`, `stateful`, `performance`, `resilience` or `auth` (`--mode`). |
| **Stateless** | Fuzzing each operation on its own, one request at a time. |
| **Stateful** | Chaining requests into sequences to find order-dependent bugs. |
| **Performance / latency SLA** | A mode that sustains load and fails endpoints slower than a threshold you set (`--latency-sla-ms`). |
| **Concurrency ladder** | A strictly increasing list of load levels (`--concurrency-steps 1,4,8`) a performance run replays an endpoint across, comparing each level's latency against the first to see if it grows under load. |
| **Load profile** | Per-endpoint latency measured at each step of a concurrency ladder — the distribution at every level, and whether that level degraded. |
| **Degradation tolerance** | How much slower a higher load level may be than its concurrency predicts before it counts as degraded — a ratio over the baseline level's p95 latency scaled by the ratio of concurrencies (`--degradation-tolerance`). |
| **Resilience** | A mode that sends each endpoint its valid request plus 10 broken versions of it and 5 repeats, and flags endpoints that fail instead of refusing cleanly. |
| **Replay** | Re-sending a saved run's recorded requests verbatim, to check whether a bug is still there. |
| **Trace** | The ordered list of requests a run actually sent, recorded so the run can be replayed. |
| **Trace (static)** | Reading the API's source code without running it to locate an endpoint's handler and the code it calls (`core_ast`). |
| **Project / analysis / run** | The three storage levels: the API you test, a replayable recipe, and one execution of that recipe. |
| **Artifact** | A file a run leaves on disk — its reports and the trace file — indexed in storage. |
| **Fidelity** | How closely a replay reproduced the original run, i.e. how much to trust its result. |
| **Strategy** | What a run generates and which extra checks judge the answers: `default` (schema-only), `security` (widened toward adversarial values), `conformance` (schema-only, also flagging response fields the contract does not declare), `smoke` (a short run of valid requests) or `exposure` (read-only fields and mass assignment). |
| **Examples per endpoint** | How many generated requests a run asks of each endpoint (`examples_per_endpoint`); without it, the strategy's own default, held under the mode's cap. |
| **Preset** | A named sequence of runs the core publishes, each with a label and a one-line question it answers (`standard`, `quick-check`, `contract-audit`, `security-scan`, `exposure-scan`, `load`, `full`, `stateful-flows`, `resilience-check`, `access-check`, `stress-ladder`); a client runs them one after the other. A user can also save presets of their own, listed beside these and seen from every project ([Saved presets](../modules/core/protocol/presets.md)). |
| **Producer contract** | An extra per-endpoint contract you supply (`--contracts`) that enriches the run beyond the OpenAPI schema. |
| **State link** | A data dependency between operations derived from the spec, letting a stateful sequence carry a value from one request into the next. |
| **Handler** | The function in your source code that serves an endpoint. |
| **Coverage of declared endpoints** | Which endpoints a run actually tested and which it left out (targeted, excluded or filtered), plus those the spec never declared that only a stateful transition reached (`reached_by_transition`). |
| **Inference producer** | The contract producer that asks an LLM for each endpoint's contract, from its spec entry and its traced source code (`producer.kind` `inference`). |
| **Agent profile** | The lens the LLM infers a contract through: `qa` for a `default`, `conformance` or `smoke` run, `security` for a `security` or `exposure` one, which also asks for attack payloads. |
| **Contract cache** | The inferred contracts kept in storage, keyed by everything that shaped the prompt, so a later run reuses them without calling the model (`run.contract_cache`). |
| **Cost estimate** | What a run's inferences would cost, priced before any model is called (`estimate_inference`). |
| **Approval token** | The token an estimate returns; a run that has inferences to pay for passes it to show those exact inferences were approved (`producer.approval_token`). |
| **Cost cap** | A spending limit in US dollars: no inference starts once the run's spend, with each inference's worst case held up front, would pass it, and the endpoints left over run schema-only (`producer.max_cost_usd`). |
| **Withheld endpoint** | In a run recorded by a core older than protocol `0.1.18`: an endpoint whose produced contract declared a risk flag but could not be used, so it was never fuzzed as a target (`disposition` `withheld`). A current core fuzzes it schema-only under the safety guard instead. |
