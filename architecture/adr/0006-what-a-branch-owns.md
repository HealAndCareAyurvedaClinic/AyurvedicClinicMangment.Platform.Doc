# ADR 0006 — What a branch owns

**Status:** accepted · **Date:** 2026-08-18 · **Backlog:** MB-001

## Context

Every row already records the branch it was created at — 47 tables carry `branch_id`
and the save path stamps it. Nothing read it, so a receptionist at one branch saw
every branch's diary, day book and stock.

Filling that gap looks like a small change: add branch to the isolation that already
confines a clinic. It is not, and the reason is worth writing down.

## The rule

> **Operational views belong to the branch. The patient belongs to the clinic.**

Today's diary, today's takings and what is on the shelf are questions about a *place*,
and answering them across branches is noise. A patient's history is a question about a
*person*, and answering it per branch is dangerous.

The consequence that drives the whole design: **where a row was recorded is not what
you filter by when reading it.** A visit is recorded at a branch and belongs in that
branch's worklist — and the same visit must appear in the patient's history whichever
branch opens it. Both are true of the same row.

## Why branch is not simply added to the clinic filter

Two reasons, and the second is the one that decided it.

**Entity Framework 8 allows an entity one query filter, and `IgnoreQueryFilters()`
drops all of them.** So branch could not go into the existing filter and then be
relaxed for patient-centric reads without relaxing the clinic at the same time.
Relaxing the branch must never be a way to leave the clinic.

**The two boundaries fail in opposite directions.** The clinic boundary separates
customers; getting it wrong exposes another clinic's data, so it fails closed and is
applied by convention to every table. The branch boundary separates places inside one
customer; getting it wrong in the closed direction **hides a patient's record from the
clinician in front of them** — an allergy recorded at the other branch. Showing one
branch another branch's appointment is untidy. Hiding an allergy is a clinical risk.

A single default was therefore wrong for both.

## Decision

The branch-owned tables split in two.

### Filtered by branch, by convention

Tables that describe a place and are never asked about a person:

`inventory` · `stock_transactions` · `stock_alerts` · `purchase_orders` ·
`purchase_order_items` · `panchkarma_rooms` · `panchkarma_sessions` ·
`doctor_schedule` · `therapist_schedule` · `appointment_slots` · `therapist_slots`

These carry branch in the query filter alongside the clinic. Filtering them can hide
nothing a clinician needs, so it is done by convention and a new table of this kind is
scoped without anyone having to remember.

### Not filtered by branch, ever

Everything else that is branch-owned — `patient_encounters` and all its children,
`appointments`, `bills`, `payments`, `refunds`, `investigations`,
`follow_up_schedule`. These are what a patient's record is assembled from. They are
stamped with the branch on write and read across the whole clinic.

Their **operational views** ask for a branch explicitly, with `AtCurrentBranch()`: the
diary for a day, a doctor's day, the worklist, a branch's outstanding bills. A read
that does not ask is a read about a person, and gets the clinic's whole answer.

### Looking across branches

`AppDbContext.AcrossAllBranches()` relaxes the branch for a block and **never** the
clinic — which is precisely why it exists rather than `IgnoreQueryFilters()`. It sets
the compared branch to zero, which makes that half of the condition true and leaves the
clinic half untouched. A test asserts that another clinic's rows stay invisible inside
the block.

### No branch established

A request or a background job that has no branch reads the clinic's rows without
restriction. Not knowing the branch is a reason to show everything the clinic owns,
never a reason to show nothing — the alternative looks like data loss.

## Consequences

**Adding a table to the filtered list is a decision, not a tidy-up.** It hides that
table's rows from other branches. Right for stock and rotas; wrong for anything a
patient's record is built from. Two tests pin both halves of the list.

**Classifying each new operational view is ongoing work.** A view that forgets
`AtCurrentBranch()` shows another branch's rows — visible, reportable, harmless to
correct. That is the failure direction this design chooses.

**The list of branch-scoped views is currently short** — the diary, a doctor's day, the
worklist, and outstanding bills and payments. The day book is assembled outside the
repositories and is not yet scoped; it should be, and it is the obvious next candidate.

**Cross-branch reporting has its mechanism but not its permission.** `AcrossAllBranches()`
is what MB-004 will hang the owner's view on; who may use it is that story's decision,
not this one's.
