# Tenant isolation

A multi-tenant API serves several organizations from one deployment. A caller of
one tenant must never reach what another tenant created, even when the endpoint
only asks for a logged-in caller. When the identities file declares a `tenant` on
its identities, the `auth` mode probes that: on an `authenticated` endpoint that
acts on a resource the run can create, one tenant's identity creates the resource
and an identity of another tenant asks for it. A success is an `access_control`
finding under the rule `tenant_isolation`.

Without a `tenant` on the identities, an `auth` run sends no such probe. The
probe adds to what the `authenticated` policy already crosses (the anonymous
request and each invalid credential, [Execution modes](execution-modes.md#auth));
it never replaces it. How tenants change the crossing of an `owner_only`
endpoint is on [Execution modes](execution-modes.md#auth) too.

## When an endpoint is probed { #when }

All of these hold:

- the endpoint's access policy is `authenticated`;
- its path names, in a path parameter, a resource the run creates: a state link
  the endpoint consumes into the path, whose bundle some operation of the run
  produces. With several, the probe uses the innermost, the one that comes last in
  the path (`/accounts/{account_id}/cards/{card_id}` probes the card);
- two tenants each declare a valid identity of the **same role**, or both without
  a role.

The **creator** is the first valid identity, in declaration order, for which
another tenant declares a valid identity of its role. The **callers** are those
identities of another tenant. An identity without a tenant, or with an invalid
credential, is never taken for another tenant, and two identities of the same
tenant are never crossed against each other. An identity declaring
[`all_tenants`](#all-tenants) neither creates the resource nor is sent for it.

### When the probe is skipped { #skipped }

An endpoint that qualifies but goes without the probe is still crossed as the
`authenticated` policy alone crosses it, so its `unprobed_reason` stays `null`.
Its [`tenant_probe_skipped`](../core/protocol/vocabularies.md#tenant-probe-skipped)
says why:

| Value | Why |
| --- | --- |
| `no_tenant_pair` | No valid identity of another tenant shares a `role` with one that could create the resource. Declare one. |
| `resource_unprovisioned` | The pair exists, but every attempt to create the resource failed, as an owner's resource fails ([Execution modes](execution-modes.md#auth)). The attempts are in the trace. |

The field is `null` when the probe was sent, on an endpoint that does not qualify,
and in a run whose identities declare no `tenant`.

!!! note "Why the roles must match"
    An administrator of one tenant may legitimately read across tenants, and a
    support role may be built to. Crossing only identities that hold the same role
    as the creator keeps the probe to one question: can a peer in another
    organization reach this resource.

## What is sent

```mermaid
sequenceDiagram
    participant Run as auth run
    participant API
    Run->>API: create the resource (creator, tenant A)
    API-->>Run: id
    Run->>API: the endpoint on that id: anonymous, each invalid credential
    Run->>API: the endpoint on that id: each caller of tenant B (one on a write)
    API-->>Run: 2xx to a caller of tenant B
    Run->>API: control: same caller, the id the endpoint draws (reads only)
    API-->>Run: 403, 404 or 410
    Run->>API: re-send: the same read, same caller, same id
    API-->>Run: the same 2xx naming the resource: confirmed
```

On a **safe read** (`GET`, `HEAD`, `OPTIONS`) every caller of another tenant is
sent. On a **write**, only the first one declared: the first write can change or
delete the resource, so a second caller would act on something else, and the run
would report a different caller from one run to the next.

The resource is created once per run under the creator and reused by every
endpoint that consumes it, as an owner's resource is; a crossing that produced a
finding creates it again for the next one.

## What a finding says { #finding }

A success of a caller of another tenant is an `access_control` finding:

| Field | Value |
| --- | --- |
| `rule_id` | `tenant_isolation` |
| `rule_description` | `identity 'bob' of tenant 'globex' reached a resource identity 'alice' created in tenant 'acme'` |
| `observation.expected` | `{policy, invalid_credential, creator, tenant, caller_tenant}`: `authenticated`, `false`, the creator's label, its tenant, and the caller's tenant |
| `observation.marker` | `authenticated` |
| `observation.location` | `caller`, the caller's label |
| `grounds` | `null`: the project's tenants declare the rule, not a producer |

> `bob` (tenant `globex`) got 200 from `GET /accounts/{id}`, a resource `alice`
> created in tenant `acme`.

A safe read answered with an empty body (none, `""`, `[]`, `{}`) is no finding: it
gave nothing of the resource away.

## How it is settled { #controls }

A **read** from another tenant is `confirmed`, a defect, on three conditions:

1. **Its answer names the resource.** The id the run bound in the path is a value
   of the response body, at any depth: a text exactly, a number by value.
2. **Its control at another id is refused.** The same read under the same caller,
   with the resource's path field at the value the endpoint draws, is answered
   `403`, `404` or `410`.
3. **It breaches again.** The read, sent once more as it was first sent (same
   caller, same resource), gets the same status and is judged a `tenant_isolation`
   breach again.

Anything less leaves the finding **unverified**, a "to review" finding counted in
`findings_unverified`, and the controls can refute it. Nothing of it is ever an
LLM suspicion ([ADR-248](adr/runners.md#adr-248)).

| What the controls showed | State | `control` | `resend` |
| --- | --- | --- | --- |
| The anonymous request or an invalid credential also got a `2xx` on the same resource | `refuted`: the endpoint is open to anyone, which the policy's own finding reports | That success | `null` |
| The control at another id: the same `2xx` with the same body | `refuted`: the endpoint answers the same whatever the id | The control | `null` |
| The control is refused (`403`, `404`, `410`), the answer names the resource, and the re-send breaches again | `confirmed` | The control | `null` |
| The same, but the re-send did not breach again (another status, or an answer that is no breach) | `unverified` | The control | The re-send |
| The same, but the re-send could not go out: the caller was retired or the run cancelled first | `unverified` | The control | `null` |
| The control is refused, but the answer does not name the resource | `unverified` | The control | `null` |
| The control gets another `2xx`, a redirect, another client error (`400`, `422`, `429`), a `5xx`, no answer, or a refused credential | `unverified` | The control | `null` |
| The control could not go out: the caller was retired or the run cancelled first, or the endpoint draws the very value the run bound | `unverified` | `null` | `null` |
| A write | `unverified`, never `confirmed` | `null` | `null` |

An unverified read's `summary` says what stopped it: *"its control at another id
was refused, and its re-send answered 404"*, or *"its control at another id was
refused, but no re-send confirmed it"*. `resend` is in the report document only
([Run detail](../core/protocol/run-detail.md#resend)).

**A write takes no control.** The value a write's endpoint draws may name a
resource the run did not create, and the run never writes on one. A write only a
policy caller's success refutes stays unverified, and its `summary` says *"a
write takes no control"*.

!!! note "What `confirmed` rests on"
    The project's identities file declares the tenants, so a resource one tenant's
    identity creates is taken as that tenant's. A resource meant to be shared
    across tenants is reported the same way: there is no opt-out per endpoint. An
    identity that legitimately acts in every tenant, such as a platform operator,
    is declared with [`all_tenants`](#all-tenants) and is never sent as another
    tenant.

## What it costs

Per endpoint probed: one request per caller of another tenant on a read, one on a
write; one control per read a caller reached; one re-send per control refused of an
answer naming the resource; and the resource's creation, once per run and again
after a finding. The controls and the re-sends are in the trace and in the
endpoint's `requests`.

## Declaring tenants { #declare }

Write `tenant` on every identity that sends valid credentials, above its
`[identities.headers]` or `[identities.login]` table:

```toml
[[identities]]
label = "alice"
tenant = "acme"
role = "member"
[identities.headers]
Authorization = "Bearer alice-token"

[[identities]]
label = "bob"
tenant = "globex"
role = "member"
[identities.headers]
Authorization = "Bearer bob-token"
```

A file that declares a tenant on some valid identities and not on others is
refused (`IDENTITIES_INVALID`: *"Declare a tenant, or all_tenants = true, on every
identity with valid credentials in <file>, or neither on any; missing on: ..."*);
an anonymous entry and an invalid one need none. The rest of the file is on the
[core REPL reference](../../user-guide/cli-reference.md#commands).

### An identity of every tenant { #all-tenants }

A platform-wide account, such as an operator or a support agent, legitimately
reads what every tenant created. Declare it with `all_tenants = true` instead of a
`tenant`:

```toml
[[identities]]
label = "operator"
all_tenants = true
role = "member"
[identities.headers]
Authorization = "Bearer operator-token"
```

It counts as declaring its tenancy, so the file is accepted. It never creates the
resource of a probe and is never sent for it as another tenant. It is never
crossed against an `owner_only` resource of an owner of a tenant, and an
`owner_only` owner acting in every tenant is crossed only by the anonymous request
and invalid credentials. Everywhere else it is crossed like any other identity.
Declaring both `tenant` and `all_tenants` on one identity is `IDENTITIES_INVALID`.

## Where to change what

| To change | Where |
| --- | --- |
| Which endpoints are probed, who creates and who calls | `runtime/runners/auth/tenancy.py` |
| How the probe joins the policy's own crossings, and why one is skipped | `runtime/runners/auth/planners.py` |
| Who is crossed against an owner's resource across tenants | `runtime/runners/auth/crossed_callers.py` |
| How the controls and the re-sends are sent | `runtime/runners/auth/tenant_ruler.py` |
| How a finding is ruled, and which refusals count | `runtime/runners/auth/tenant_rulings.py` (`TENANT_REFUSAL_STATUSES`) |
| Whether a re-send breaches again | `breaches_again`, `runtime/runners/auth/judged.py` |
| How a group settles by its ruling | `runtime/runners/auth/tenant_settlement.py` |
| Whether an identity may declare `all_tenants` | `Identity`, `models/runtime/execution.py` |
| What the oracle reports | `runtime/oracles/access_control.py` |
