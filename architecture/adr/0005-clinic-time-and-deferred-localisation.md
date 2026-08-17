# ADR 0005 — Clinic time, and why country and locale are deferred

**Status:** accepted · **Date:** 2026-08-15 · **Backlog:** MT-007 (partly implemented, deliberately)

## Context

MT-007 asked for three settings per clinic: **time zone**, **country** and **locale**.

Looking at what the code actually does with dates changed the shape of the answer, so
this ADR records both halves — what was built, and what was deliberately not.

### What was already right

Timestamps are UTC and always have been: **63** columns default to
`SYSUTCDATETIME()`, and the audit trail is UTC throughout. The five `GETDATE()`
defaults are all in `DB_Scripts.sql`, which is not run.

### What was already right for a different reason

"Today's appointments" is computed **in the browser**
(`doctor-worklist.component.ts`), so it is the user's own date and stays correct
regardless of where the server is. Date and number formatting is likewise done by
Angular against the browser's locale.

This matters: the failure I had expected — a dashboard showing the wrong day —
does not exist, because that decision was never made on the server.

### What was wrong

Ten places asked the **server** what day it was, and the server has always been in
India, so nobody noticed. On Azure the server will be UTC, and for five and a half
hours out of every twenty-four the two disagree:

| Where | Consequence on a UTC server |
|---|---|
| `PatientService` | `REG-20260815-0001` stamped with the previous day between 00:00–05:30 |
| `PharmacyService` | The same for `BILL-20260815-`, and the default date on a bill |
| `StockOperationsService` | "Has this batch expired today" off by one for the same window |

Narrow, but wrong — and it appears the day the deployment moves, not when a second
country does.

## Decision

### Time zone: implemented

`tenants.time_zone`, an **IANA** identifier, defaulting to `Asia/Kolkata`.

IANA (`Asia/Kolkata`) rather than Windows (`India Standard Time`) because IANA is the
portable form and the deployment target is Linux. Verified that .NET 8 resolves IANA
identifiers on Windows as well, so a developer's machine behaves like production —
this was worth checking rather than assuming, and the check is a test.

`IClinicClock` supplies `Today`, `Now` and `TimeOfDay` **at the clinic**, and the ten
call sites use it instead of `DateTime.Today`. It is deliberately **not** for
timestamps; those stay UTC.

No `CHECK` constraint listing valid zones. That list belongs to the operating system,
it changes when governments change their minds, and a constraint written today would
start rejecting a legitimate zone the first time that happened. The application
validates against the runtime's own list instead.

**A missing or unresolvable zone falls back** to the platform default, loudly logged.
This is deliberately unlike the clinic id, which refuses outright — and the
difference is what going wrong costs. A missing clinic id means reading or writing
somebody else's data. A missing time zone means a date boundary in the wrong place
for a few hours.

Proved through the API by putting a clinic in `Pacific/Kiritimati` (UTC+14) and
watching a patient created at `2026-08-17` UTC come back as `REG-20260818-0001`.

### Country and locale: deferred, and here is the reasoning

**Nothing on the server formats anything.** Dates, numbers and currency are all
formatted by the browser, against the user's own locale, which is already correct and
already varies per user rather than per clinic — which is the better answer anyway. A
receptionist who prefers a different date format should get it, and a clinic-level
locale would take that away.

Adding `country` and `locale` now would mean two columns that nothing reads. That is
the trap ADR 0004 avoided for `isolation_mode` by making the platform refuse to serve
what it cannot honour — and there is **no equivalent honest guard here**. There is no
way for the platform to refuse to format something.

So they are deferred rather than added.

**Add `locale`** when something server-side must format for a person: a PDF or an
email generated on the server. The prescription PDF is generated in the browser today.

**Add `country`** when something depends on it: tax rules, phone-number validation,
regulatory reporting, or an address format. All of those are real and none of them
exist yet.

Until then, the settings would be a record of intent rather than configuration, and a
record of intent belongs in this document.

## Consequences

**MT-007 is partly done on paper.** That is a deliberate choice and this ADR is the
justification; the story should be split rather than marked complete.

Left alone and worth knowing:

- **`Validators.cs` uses `DateTime.Today`** for "date of birth must be in the past".
  It is a static validator with no dependency injection, and a birth date being
  judged against a boundary five hours out is harmless.
- **`WeatherForecastController`** is scaffolding from the project template and still
  uses `DateTime.Now`. It should be deleted, which is a tidy-up rather than this story.
- **Legacy abbreviations such as `IST` resolve** and even give the right offset here.
  They are still the wrong thing to store — ambiguous between regions, and carrying no
  daylight-saving history — so the stored form is region/city. There is a test saying
  so, because being surprised by this later would be worse than the line of code.
