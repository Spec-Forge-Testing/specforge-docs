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
tenant are never crossed against each other.

When the resource cannot be created, every attempt failing as an owner's resource
fails ([Execution modes](execution-modes.md#auth)), the endpoint is crossed as the
`authenticated` policy alone crosses it, and no `unprobed_reason` is set. The
attempts to create it are in the trace.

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
    API-->>Run: the control's answer settles the finding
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

A success of another tenant's caller is reported **unverified** by default: a
"to review" finding, counted in `findings_unverified`, never `confirmed` and never
an LLM suspicion. Its controls can only refute it or leave it standing
([ADR-240](adr/runners.md#adr-240)).

| What the controls showed | State | `control` |
| --- | --- | --- |
| The anonymous request or an invalid credential also got a `2xx` on the same resource | `refuted`: the endpoint is open to anyone, which the policy's own finding reports | That success |
| A read, sent again under the same caller with the resource's path field at the value the endpoint draws: the same `2xx` with the same body | `refuted`: the endpoint answers the same whatever the id | The control |
| That control is refused: any answer but a `2xx`, a `5xx` or a refused credential | `unverified`: the id is what opened the resource | The control |
| That control gets another `2xx`, a `5xx`, no answer, or a refused credential | `unverified` | The control |
| The control could not go out: the caller was retired or the run cancelled first, or the endpoint draws the very value the run bound | `unverified` | `null` |
| A write | `unverified` | `null` |

**A write takes no control.** The value a write's endpoint draws may name a
resource the run did not create, and the run never writes on one. A write only a
policy caller's success refutes stays unverified.

## What it costs

Per endpoint probed: one request per caller of another tenant on a read, one on a
write; one control per read a caller reached; and the resource's creation, once per
run and again after a finding. The controls are in the trace and in the endpoint's
`requests`.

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
refused (`IDENTITIES_INVALID`); an anonymous entry and an invalid one need none.
The rest of the file is on the
[core REPL reference](../../user-guide/cli-reference.md#commands).

## Where to change what

| To change | Where |
| --- | --- |
| Which endpoints are probed, who creates and who calls | `runtime/runners/auth/tenancy.py` |
| How the probe joins the policy's own crossings | `runtime/runners/auth/planners.py` |
| How the controls are sent | `runtime/runners/auth/crossing.py` |
| How a finding is ruled and settled | `runtime/runners/auth/tenant_controls.py` |
| What the oracle reports | `runtime/oracles/access_control.py` |
