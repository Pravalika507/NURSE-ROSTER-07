# Dynamic Scheduling Plan
# Nurse Roster System
# Date: 2026-05-05

---

## WHY WE ARE CHANGING

Old system used a fixed time in .env (e.g. SCHEDULE_HOUR=10).
Problem: If cron fires at 10 AM and a nurse registers at 11 AM,
that nurse has NO shift for the entire day.
Problem: Night shift starts at 1 AM. If cron fires at 10 AM,
the nurse finds out their shift 9 hours AFTER it already started.

New system: No fixed time. Runs every 30 minutes. Always checks
and fills what is missing.

---

## WHAT WE REMOVE

1. SCHEDULE_HOUR from .env
2. SCHEDULE_MINUTE from .env
3. SCHEDULE_HOUR from core/config.py
4. SCHEDULE_MINUTE from core/config.py
5. The fixed cron job in scheduler.py that used those values

---

## WHAT WE ADD

1. One interval job in scheduler.py — runs every 30 minutes
2. Immediate scheduling logic in nurses/router.py — fires when nurse is registered

---

## PART 1 — THE 30-MINUTE INTERVAL JOB

### When does it run?
Every 30 minutes from the moment the backend starts.
Example: backend starts at 9:15 AM → fires at 9:15, 9:45, 10:15, 10:45 ...

### What does it check each time it fires?

---

#### CHECK 1 — Does today have a schedule?

Question: Are there any "scheduled" rows in the Schedule table for today?

IF NO (count = 0):
  → Run generate_schedule(today)
  → This fills all shifts for today for all departments

IF YES (already generated):
  → Do nothing. Skip.

---

#### CHECK 2 — Does tomorrow have a schedule?

Question: Are there any "scheduled" rows in the Schedule table for tomorrow?

IF NO (count = 0):
  → Run generate_schedule(tomorrow)
  → This fills all shifts for tomorrow for all departments
  → Nurses get notification tonight for tomorrow's shift
  → Night shift starting at 1 AM tomorrow is already planned

IF YES (already generated):
  → Do nothing. Skip.

---

#### CHECK 3 — Any nurse with no shift today?

Question: Is there any nurse whose joining_date <= today
          AND they have no Schedule row for today?

FOR EACH such nurse found:
  → Find their department
  → Count nurses already assigned to each shift today in that department
  → Find the shift with the LEAST nurses (most understaffed)
  → Assign this nurse to that shift
  → Create Schedule row in DB
  → Send in-app notification immediately
  → Send email immediately

IF no such nurse found:
  → Do nothing. Skip.

---

## PART 2 — IMMEDIATE SCHEDULING WHEN NURSE IS REGISTERED

### When does it trigger?
The moment the WIC saves a new nurse (POST /nurses/).

### Decision flow:

```
WIC registers nurse
        |
        v
Is date_of_joining <= today?
        |
       YES                          NO
        |                           |
        v                           v
Does nurse already              Do nothing.
have a schedule today?          Interval job will pick
        |                       them up on their
       NO         YES           joining date.
        |          |
        v          v
Find most       Skip.
understaffed    (Already
shift today     assigned)
in their dept
        |
        v
Assign nurse to that shift
Create Schedule row
Send notification
Send email
```

---

## PART 3 — HOW generate_schedule(date) WORKS

This function is called by the interval job for today or tomorrow.

### Step 1 — Load departments
Load all active departments that belong to this hospital.

### Step 2 — Load shifts
Load Morning, Afternoon, Night shifts.

### Step 3 — For each department, find available nurses

A nurse is available if ALL of these are true:
  - is_active = True
  - date_of_joining <= schedule_date  (already joined by that date)
  - NOT on approved leave on schedule_date
  - No existing Schedule row for schedule_date (not already assigned)
  - fatigue_score < 80 (not too tired)
  - role = "nurse" (WIC is never scheduled)

### Step 4 — Distribute nurses evenly across shifts

Total available = 6 nurses, Total shifts = 3
Per shift cap = 6 / 3 = 2 nurses per shift

Fill Morning first → then Afternoon → then Night
Each gets 2 nurses maximum.

If only 4 nurses available:
  Morning = 2, Afternoon = 1, Night = 1 (spread evenly, no shift gets zero)

### Step 5 — Score each nurse for each shift

Higher score = better fit for this shift.

Scoring:
  + Skill match with department requirements   (up to 150 points)
  + Shift preference matches this shift        (50 points)
  + Did NOT work this same shift yesterday     (40 points)
  + Fewer consecutive days worked              (up to 30 points)
  + Full-time employment type                  (10 points)

Best scorer fills the shift slot first.

### Step 6 — Nurses who did not get a shift

These nurses get a rest_day row in the Schedule table.
They receive notification: "Rest Day — no shift on [date]"
They do NOT receive an email for rest days.

### Step 7 — Commit all rows to database

All Schedule rows (scheduled + rest_day) saved in one transaction.

### Step 8 — Send notifications and emails

Every nurse with a real shift gets:
  - In-app notification: "Your Morning shift (07:00-15:00) in ICU on 06 May"
  - Email: same information in formatted template

---

## PART 4 — JOINING DATE SCENARIOS

All scenarios based on: today = 05 May 2026

---

### Scenario 1: Nurse joined yesterday (04 May), registered late

  date_of_joining = 04 May
  Nurse added to system: 05 May at 2:00 PM

  What happens:
  → Registration saved
  → System checks: date_of_joining (04 May) <= today (05 May) → YES
  → System checks: does nurse have schedule for today? → NO
  → Immediately assigns to most understaffed shift today
  → Nurse gets notification at 2:00 PM for today's shift

---

### Scenario 2: Nurse joining today, registered this morning

  date_of_joining = 05 May
  Nurse added to system: 05 May at 10:00 AM

  What happens:
  → Registration saved
  → System checks: date_of_joining (05 May) <= today (05 May) → YES
  → Immediately assigns to most understaffed shift today
  → Nurse gets notification at 10:00 AM

---

### Scenario 3: Nurse joining tomorrow

  date_of_joining = 06 May
  Nurse added to system: 05 May at 3:00 PM

  What happens:
  → Registration saved
  → System checks: date_of_joining (06 May) <= today (05 May) → NO
  → No immediate assignment
  → Tonight interval fires → generates tomorrow (06 May) schedule
  → date_of_joining (06 May) <= tomorrow (06 May) → YES → included
  → Nurse gets notification tonight for tomorrow's shift

---

### Scenario 4: Nurse joining next week

  date_of_joining = 12 May
  Nurse added to system: 05 May

  What happens:
  → No immediate assignment
  → Each night interval generates the next day's schedule
  → On 11 May night: generates 12 May schedule
  → date_of_joining (12 May) <= 12 May → YES → included
  → Nurse gets notification on 11 May night for 12 May shift

---

### Scenario 5: Night shift nurse (1 AM - 7 AM)

  Shift: Night 01:00 AM → 07:00 AM
  Today: 05 May

  What happens:
  → Interval fires on 05 May evening (e.g. 6:30 PM)
  → Check: does 06 May have a schedule? NO
  → Generate 06 May schedule
  → Night shift (starting 06 May 1:00 AM) is planned at 6:30 PM on 05 May
  → Nurse gets notification 6+ hours before the shift starts ✅

  Old system with .env = 10 AM:
  → Schedule generated 10 AM on 06 May
  → Night shift started at 1 AM on 06 May
  → Nurse notified 9 hours AFTER their shift already started ❌

---

### Scenario 6: Backend restarts at 9 AM

  Today's schedule was generated last night.
  Backend restarts at 9 AM.

  What happens:
  → Interval starts
  → Check: does today have a schedule? YES → skip ✅
  → Check: does tomorrow have a schedule? YES → skip ✅
  → No duplicate schedules created ✅

---

### Scenario 7: Nurse already existing (not new)

  Nurse has been in the system for months.

  What happens:
  → Every night, interval generates tomorrow's schedule
  → Existing nurse is included automatically
  → Gets notification and email every night for next day ✅

---

## PART 5 — WHAT STAYS THE SAME

These do NOT change:

  - Absence detection job (every 30 min) → unchanged
  - XGBoost retraining job (2:00 AM nightly) → unchanged
  - Weekly OR-Tools solver (Sunday midnight) → unchanged
  - Pre-shift reminder job (every 15 min) → unchanged
  - Manual "Generate Schedule" button for WIC → unchanged
  - Replacement engine logic → unchanged
  - All notifications and emails → unchanged
  - Face check-in attendance → unchanged

---

## PART 6 — FILES TO CHANGE

  File 1: backend/.env
    REMOVE: SCHEDULE_HOUR=15
    REMOVE: SCHEDULE_MINUTE=56

  File 2: backend/core/config.py
    REMOVE: SCHEDULE_HOUR: int = 22
    REMOVE: SCHEDULE_MINUTE: int = 0

  File 3: backend/utils/scheduler.py
    REMOVE: Job 1 (fixed cron daily_schedule)
    ADD:    Interval job every 30 minutes (smart_schedule_check)
            - checks today, tomorrow, unscheduled nurses

  File 4: backend/api/nurses/router.py
    ADD:    After db.commit() for new nurse
            If date_of_joining <= today → immediate assignment logic

---

## PART 7 — WHAT THE WIC SEES

  Before this change:
    WIC adds nurse at 11 AM.
    Schedule already ran at 10 AM.
    Nurse has no shift today.
    WIC confused — why is new nurse not in schedule?

  After this change:
    WIC adds nurse at 11 AM.
    Within 30 minutes (or instantly if joining_date = today),
    nurse appears in today's schedule.
    No confusion. No manual steps needed.

---

## PART 8 — EDGE CASES HANDLED

  1. What if two interval jobs fire at the same time?
     → Check "does schedule exist" prevents duplicate rows.
     → Only generates if count = 0.

  2. What if nurse is added twice by mistake?
     → Email unique constraint prevents duplicate user.

  3. What if hospital has no nurses yet?
     → Interval runs, finds no available nurses, logs warning, skips.

  4. What if all nurses are on leave tomorrow?
     → Tomorrow's schedule has zero assigned nurses.
     → WIC gets alert: "No nurses available for [date]"

  5. What if backend is down at night?
     → When backend restarts, first interval fires immediately.
     → Detects missing schedule for today → generates it right away.

---

END OF DOCUMENT
