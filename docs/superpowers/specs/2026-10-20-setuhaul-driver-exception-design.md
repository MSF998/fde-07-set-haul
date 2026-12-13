# SetuHaul Driver Exception & Dock Slot Coordination: v1 Design

Source brief: `assignment_brief.pdf`. Data: `setuhaul_schema_and_seed.sql`, `setuhaul_database_guide.md`, `setuhaul_data_dictionary.csv`.
Items marked **(call)** are the designer's choices, not stated by the owner. Everything else was decided by the owner.

## 1. Intent and why

A driver who may miss a warehouse appointment reports it by chat. The hard part is not answering one driver; it is handling many drivers at once when they want the same few feasible slots, without ever making a conflicting or infeasible promise. Success is not "the chatbot answered": it is that an exception becomes a feasible, current, clearly communicated plan without creating a conflict for another driver.

This is a classroom case (FDE Academy). v1 must be a credible, demonstrable solution and the owner must be able to explain and defend every design decision.

## 2. Goals

- Conversational exception handling: report a delay, clarify, ask for options, add constraints, compare, choose, change mind, ask status, fall back.
- Deterministic, trustworthy allocation: feasibility, holds, confirmation and priority are never decided by the LLM.
- Correct under contention: provable absence of double-booking.
- Visible trust layer: the audience can see slot states, competing requests, who won and why.
- Safe failure: no feasible slot or contradictory data leads to human escalation, never an invented answer.

## 3. Non-goals

- Facility-wide scheduling engine / optimiser (optional extension in the brief; deferred beyond v1).
- Postgres (v1 uses SQLite), live GPS, national route/fleet optimisation.
- Carrier selection, rate negotiation, driver-safety decisions, customs/hazmat/legal workflows, commercial penalty approval.

## 4. Anti-goals (a failure even if it technically works)

- Two drivers promised the same slot.
- An option shown to a driver that was already infeasible or taken (stale guidance) without the driver being told.
- Treating a proposed or pending change as confirmed.
- The LLM deciding capacity, compatibility or priority.
- Treating the stated delay (e.g. repair time) as the arrival-time shift.

## 5. Constraints and decided stack

| Area | Decision |
|---|---|
| Language / UI | Python, Streamlit |
| LLM | OpenRouter (model choice left to builder) |
| Database | SQLite, built from the repo's `setuhaul_schema_and_seed.sql`. The `.db` file is not in the repo, so it is generated. |
| Scope | Chat agent plus single-slot allocation |
| Layout | Left: driver chat. Right: facility panel with slot grid (dock x time: available/held/confirmed/blocked), competing-requests queue (priority, ETA, winner and why), audit log. |
| Operating snapshot | 4 Aug 2026, Asia/Kolkata. Timestamps are ISO-8601 with +05:30. |

## 6. Architecture: two layers

**Chat agent (LLM).** Understands free text, resolves which shipment is meant (ask when a driver has several), asks only for what is missing or ambiguous, keeps thread context across corrections, explains options and status in plain language, resumes the same thread when the driver returns. It acts only through controlled tools and never makes allocation decisions.

**Allocation layer (deterministic Python and SQL).** Owns feasibility, holds, confirmation, priority and escalation.

- Conversation identity: authenticated `driver_id` = session; one active exception = one thread (`exception_id`); the thread carries shipment context and state (known, unclear, status of any proposed change).
- ETA: the effective ETA is the latest declared ETA (`v_latest_eta`); a stated delay is not assumed to equal the ETA shift. Uncertainty is carried and communicated.
- Feasibility of a slot for a shipment: arrival possible before window start; within facility operating hours (and rules, e.g. last allowed start, manual approval after 21:00); dock supports vehicle type, product class and reefer need; unload duration fits; facility rules (including time-limited ones); dock not blocked or in maintenance; slot not occupied.
- Slot lifecycle: **shown** (reserves nothing) -> **held** (driver chose it; short hold, about 5 minutes **(call)**) -> **requested/pending warehouse confirmation** -> **confirmed**. Holds expire; expired, replaced or invalidated options are communicated to the driver. A failed warehouse message is never treated as confirmation.
- Concurrency: each hold/confirm runs in a short immediate-write SQLite transaction that re-checks feasibility and availability, backed by the existing unique index `ux_active_appointment_per_slot`. Duplicate messages and retries are idempotent (dedupe key). **(call: exact hold storage, e.g. extending appointments with a hold status or a separate hold record, left to the builder.)**
- Allocation policy when demand exceeds capacity: shipment priority first, then earliest feasible arrival, then first-come-first-served. The reason is stored and shown to a driver who does not get their preferred slot.
- Re-validation: options are re-checked when ETA changes, a slot is cancelled, or a dock is blocked after options were discussed.

## 7. Human control and escalation

Escalate to a human coordinator, with a case summary, when: no feasible same-day slot exists; information is contradictory; a warehouse reply conflicts with the stored schedule; a regulated load or emergency appears; anything touching safety, penalties or commercial exceptions. The escalation queue is shown in the facility panel. **(call: a simple queue is sufficient.)** The agent never invents an answer in these cases.

## 8. Demo (expected demonstration)

1. One driver reports a delay and answers clarification questions.
2. The driver asks for later options, compares them, adds a constraint (e.g. leave by 9 PM).
3. At least 10 drivers compete for 3-4 compatible slots at one facility in an evening window.
4. Two drivers choose the same option within seconds; exactly one wins and the other is told why and offered alternatives.
5. A cancellation frees a slot during an active conversation; a shown option changes or disappears and the driver is told.
6. A duplicate message does not create a duplicate action.
7. At least one case ends in escalation because no safe automated outcome exists.

The seed data covers many of these cases (see the database guide section 6). A script **(call)** generates extra drivers/exceptions for the 10-driver contention scenario, since the seed has only 15 drivers and 21 shipments.

## 9. Proof of no double-booking

An automated concurrency test (parallel hold/confirm attempts on the same slot; assert exactly one active appointment), plus an audit log of every decision, hold, expiry and escalation visible in the panel **(call)**.

## 10. Success measures (from the brief; the demo should be able to report them)

Time to usable outcome; share resolved without manual takeover; conflicting/duplicate allocations (target zero); options later found infeasible; correct no-feasible-slot escalations; average driver waiting after rescheduling; slot utilisation; priority-policy violations; clarification turns.

## 10a. Calls made after builder review (designer's choices; owner to check)

- **Warehouse is simulated (call).** A mock warehouse with a confirm/reject control in the facility panel and optional failure injection (failed message, conflicting reply). A pending request occupies the slot (it counts as active under the unique index) until confirmed, rejected or timed out; the timeout is configurable.
- **Clock is simulated (call).** "Now" starts at the 4 Aug 2026 snapshot and is controllable in the demo, so hold expiry and "leave by 9 PM" constraints can be shown and tested deterministically. "Same-day" means before facility close on the simulated date.
- **Contention data is constructed (call).** The generator builds the evening scenario so that exactly 3-4 slots are feasible for 10+ drivers, on top of the seed.
- **Priority and risk flags come from data, not chat (call).** Priority is `shipments.priority_code`. Regulated loads and emergencies come from structured fields and the existing human-review flag. The LLM may raise a flag for review but never sets priority.
- **Demo sessions (call).** One Streamlit window with a driver switcher plus a scripted "race" control that fires two or more choices concurrently; the concurrency test is separate and automated.
- **Re-validation is pull plus panel push (call).** A driver's option is re-checked on their next message and before any hold or confirm; the facility panel updates live. The agent tells the driver as soon as they next interact.
- **Success measures (call).** Computed from the audit log; only a few headline ones (conflicts, escalations, clarification turns) are shown in the panel. The audit log stores timestamps and outcomes sufficient for all nine.

**Open, owner decision needed:** whether a higher-priority request may take a slot already held by a lower-priority driver (see the message to the owner).

## 11. Left to the builder

LLM model and prompt design; tool interface between agent and allocation layer; hold storage design; hold duration tuning; how the generator makes the contention scenario; test structure; Streamlit state handling for simultaneous "drivers" in a demo (e.g. multiple simulated sessions).
