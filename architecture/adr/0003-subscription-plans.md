# ADR 0003 — What a clinic is paying for

**Status:** accepted · **Date:** 2026-08-15 · **Backlog:** MT-005

## Context

Commercial arrangements were about to be written into code. Without somewhere to
put them, "this clinic may have three branches" becomes a condition somewhere
naming that clinic, and every commercial change becomes a deployment.

## Decision

A `subscription_plans` table holding the product's price list, and a nullable
`tenants.plan_id` saying which plan a clinic is on.

### Plans are shared, not per-clinic

`subscription_plans` carries **no** `tenant_id`. It is the price list itself — the
same rows for every customer — so it is classified as product data alongside menus
and screens. What is per-clinic is which of those rows a clinic points at.

### Null means "no plan", and no plan means unrestricted

`plan_id` is nullable. Null is the honest state of the clinic already running: it
predates any commercial arrangement.

**Null must therefore mean unrestricted, not unusable.** A clinic that has been open
for months must not stop working the day this ships.

That leniency is a debt, not a design. Once entitlement is actually enforced, every
clinic needs a plan and null becomes a hole rather than a courtesy. **Resolve every
null `plan_id` before enforcement lands.**

### Limits live on the plan, and nothing reads them yet

`max_branches` and `max_users` are on the plan because that is a limit's natural
home, and scattering them later would mean revisiting every caller. Nothing enforces
them — that is a separate story, and the API says so in its own response rather than
letting anyone assume otherwise.

**Null means unlimited**, deliberately: a limit added later defaults to unlimited and
so cannot silently restrict a customer who was never told about it.

### No plans are seeded

What the plans are and what they cost is a commercial decision. Inventing prices in
a migration would put fiction in the database. Plans are created through
`POST /api/platform/plans`.

### Plan changes are audited, not kept in a second table

Changing plan is expected to happen repeatedly, and every change to the clinic row
already goes to `audit_log` with old and new values. `plan_started_at` records when
the current plan began, and is cleared when a clinic comes off a plan so a stale date
cannot be read as though it were still on something.

**If billing ever needs to reconstruct plan periods** — "on Starter until March, on
Growth after" — that should be a `tenant_plan_periods` table written at the same
time as the change. Deriving money from audit JSON is fragile, and it is the wrong
moment to discover that. This is the trigger to watch for.

## A defect this uncovered

The audit trail assumed every change happens inside a clinic, so `audit_log.tenant_id`
was mandatory. That holds for everything a clinic does and fails for everything the
platform does to shared data — the price list being the first case to arrive.

The failure mode was worse than a refusal. The plan row was written and committed,
and only then did the audit row fail, so the caller was told the plan already existed
while the plan sat in the database. Three plans were created that way while every
attempt reported a conflict.

`audit_log.tenant_id` is now nullable, and null means what it says: this change was
not made inside any clinic. It is the **only** table where a null clinic is allowed,
and it is allowed because an audit row describes a change rather than belonging to a
clinic's data. Clinics cannot see those rows — their filter compares `tenant_id` to
their own id, and null is never equal to anything.

## Consequences

Withdrawing a plan (`is_active = 0`) stops new clinics being moved onto it; clinics
already on it stay. Deleting a plan is not possible while a clinic references it, by
foreign key.

Still open: nothing distinguishes a plan's *features* from its *limits*. If boolean
entitlements are needed — "this plan includes Panchakarma scheduling" — they should
be a `subscription_plan_features` table rather than more columns, so adding one is
data rather than a migration.
