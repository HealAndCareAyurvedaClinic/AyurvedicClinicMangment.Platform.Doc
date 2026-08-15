# ADR 0002 — A clinic's lifecycle

**Status:** accepted · **Date:** 2026-08-15 · **Backlog:** MT-004

## Context

A clinic used to be either usable or not, held in an `is_active` bit. That single
flag was hiding three quite different situations:

- a clinic being set up, which has never been open;
- a clinic stopped for non-payment, which is expected back;
- a clinic that has left.

Support cannot tell those apart from a `0`, and none of them can be reported on.

The flag also did not work. Of the four ways a request could be traced to a clinic,
only two checked whether that clinic was active. Suspending a clinic left existing
tokens working for up to a day, and left a new sign-in naming the clinic on the
request working indefinitely. That was fixed first, separately, because it applied
to the flag that already existed.

## Decision

Four statuses on `tenants.status`, replacing `is_active`:

| Status | Meaning | Usable |
|---|---|---|
| `Pending` | Being set up. Has never been open. | No |
| `Active` | Open for business. | **Yes** |
| `Suspended` | Stopped, and expected back. Everything kept. | No |
| `Deactivated` | The relationship has ended. Data kept, nobody can reach it. | No |

`is_active` is **replaced, not kept alongside**. Two columns that must agree
eventually disagree, and then nobody knows which is right.

### Allowed transitions

```
                 ┌──────────────────────────────┐
                 ▼                              │
   Pending ──────────▶ Active ◀────────▶ Suspended
      │                  │                   │
      │                  ▼                   │
      └───────────▶ Deactivated ◀────────────┘
                         │
                         └──▶ Active  (recovery from a mistake)
```

| From | May become | May **not** become, and why |
|---|---|---|
| `Pending` | `Active`, `Deactivated` | `Suspended` — nothing has happened yet, so there is nothing to suspend |
| `Active` | `Suspended`, `Deactivated` | `Pending` — onboarding has happened and cannot un-happen |
| `Suspended` | `Active`, `Deactivated` | `Pending` — same reason |
| `Deactivated` | `Active` | `Pending`, `Suspended` — a clinic that has left is not "temporarily stopped" |

`Deactivated → Active` is deliberately allowed. Deactivating the wrong clinic is a
mistake somebody will make, and a status with no way out is how that mistake ends up
being fixed with an `UPDATE` typed against production — which is worse than allowing
it here, where it is checked, reasoned and recorded.

The table lives in `TenantLifecycle`, in one place, and each row above is a test.

## Enforcement

Whether a clinic may be used is checked **once**, in `TenantResolutionMiddleware`,
after the clinic has been established and regardless of which of the four routes
established it. Anything other than `Active` is refused with `403` and a reason.

A suspended clinic still *resolves* — it is refused with an explanation rather than
reported as unidentifiable, which is what used to happen and told nobody anything.
Deleted clinics remain invisible; those really are gone.

The answer is cached for **30 seconds**, against 5 minutes for name resolution.
Somebody suspending a clinic needs it to stop, and five minutes is not what they
meant. Changing the status evicts the entry, so in practice it is immediate; the TTL
only bounds a change made directly in the database.

## Who may change it

A platform operator, through `PUT /api/platform/clinics/{tenantId}/status`, holding
the provisioning key. **A reason is always required** — a clinic found suspended
months later with no explanation is a support call nobody can answer.

## No separate history table

Every change to every row already goes to `audit_log` with its old and new values,
so the trail exists. A second history table would be a second thing to keep correct.

`status_reason` and `status_changed_at` are denormalised onto the row because "why is
this clinic suspended" is asked far too often to be worth a join into the audit trail.

## Consequences

Provisioning creates clinics `Active`, because it produces a clinic that is ready to
use — branch, roles and an administrator who can sign in. `Pending` is available via
`startAs` for an onboarding flow that stops short of that.

Still open: nothing distinguishes *why* a clinic is suspended in a way the product can
act on — non-payment might warrant a different message to the user than an
investigation. If that becomes necessary, it is a reason **code** alongside the free
text, not more statuses.
