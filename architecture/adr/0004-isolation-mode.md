# ADR 0004 — Where a clinic's data lives

**Status:** accepted · **Date:** 2026-08-15 · **Backlog:** MT-006

## Context

Some customers will eventually require their data to sit in a database of its own —
a contract term, a regulator, or simply a large customer who asks. The platform will
need to know which customers those are before it can route them anywhere.

## Decision

`tenants.isolation_mode`, holding one of two values:

| Mode | Meaning | Servable today |
|---|---|---|
| `Shared` | This database, alongside every other clinic, kept apart by `tenant_id` and the query filters | **Yes** |
| `DedicatedDatabase` | A database of its own | No |

**`Shared` is the default**, in the database (`DF_tenants_isolation_mode`) and in code
(`TenantIsolation.Default`). Every clinic is `Shared` today.

The values are constrained in both places — a `CHECK` constraint and an enum — and a
test asserts the two lists match, because a mode present in one and not the other
makes rows unwritable.

## The setting is inert, but it is not a lie

The obvious danger with a flag nothing reads is that somebody sets it and believes
it: a clinic marked `DedicatedDatabase` while its data quietly stays in the shared
database — which is precisely the promise that flag makes to a customer. Marking it
would create a false record of a guarantee, and the false record is worse than the
missing feature.

So the platform **refuses to serve any clinic it cannot place correctly**:

- **Provisioning** refuses to create a clinic set to anything it cannot route
  (`409`), rather than creating a clinic whose setting it will not honour.
- **Request handling** refuses a clinic whose mode it cannot serve (`503`) and logs
  it as an error, rather than serving that clinic from the shared database.

Verified by setting the flag directly in the database, behind the API, and confirming
sign-in returns `503` rather than succeeding.

`TenantIsolation.Servable` is the list that makes this true, and it grows when routing
is built — not before.

## Cache

Whether a clinic may be used and where it should be served from are one question,
asked on every request, so they are one query and one cache entry held for **30
seconds**.

The first attempt gave isolation its own five-minute entry, on the reasoning that
moving a clinic to another database is a migration rather than a setting somebody
flips. That reasoning was wrong in the way that matters: it meant a clinic marked
`DedicatedDatabase` would keep being served from the shared database for up to five
minutes — the exact window the check exists to close.

## Consequences

Nothing routes anywhere yet, and this ADR does not pretend otherwise. What it buys is
that the answer for each clinic is recorded in the schema rather than in a list
somebody maintains by hand, and that the recorded answer cannot be quietly wrong.

Still open, and all of it belongs to the routing story rather than this one:

- **There is no way to change the mode through the API**, deliberately. Flipping it
  without moving the data is exactly the failure above; the change has to be part of
  a migration that moves the data, and that migration does not exist.
- **`DedicatedSchema` is not offered.** Two modes were asked for; a third that nobody
  can serve is a third thing to get wrong.
- **Connection routing, per-tenant migrations and backup-per-tenant** are all
  unbuilt. Adding a mode to `Servable` before those exist would reintroduce precisely
  the dishonesty this design avoids.
