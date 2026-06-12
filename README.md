# Hilo Flight Scheduler

A runnable lesson-booking slice for a flight school scheduling system. It lets a student view real availability, book a one-hour lesson with an instructor and aircraft, cancel within policy, and relies on transactional booking logic plus database constraints so two students cannot both hold the same instructor or aircraft at the same time.

The project is intentionally small: it proves the scheduling heartbeat instead of trying to become a full flight school platform. The required one-page memo is in `ONE_PAGER.md`; the required decision log is in `DECISIONS.md`.

## What is implemented

- Seed data for 3 instructors, 2 shared aircraft, weekly instructor availability, weekly aircraft availability, and 4 students.
- A browser UI for selecting a student/date, viewing available instructor-aircraft combinations, booking a lesson, and cancelling active bookings.
- A JSON API for health, students, instructors, aircraft, availability, bookings, and cancellation.
- A SQLite data model with students, instructors, aircraft, availability windows, and bookings.
- Booking validation that checks student, instructor, aircraft, time boundary, future time, instructor availability, aircraft availability, and existing active conflicts.
- Database-backed concurrency protection using `BEGIN IMMEDIATE` transactions, overlap checks, and partial unique indexes for active instructor, aircraft, and student slots.
- A deliberate cancellation policy: students may self-cancel until 12 hours before lesson start; later self-service cancellation is rejected.
- Automated tests for availability, successful booking, conflict prevention, concurrent booking races, cancellation policy, invalid slots, and an end-to-end API smoke flow.

## Requirements

Python 3.11 or newer. No third-party packages are required.

## Run from a clean checkout

From the project root:

```bash
python run.py
```

On Windows, this may be:

```powershell
py -3.11 run.py
```

Then open:

```text
http://127.0.0.1:8080
```

The app automatically creates and seeds `data/hilo_scheduler.sqlite3` if it does not exist.

To recreate the database:

```bash
python run.py --reset-db
```

To initialize the database without starting the server:

```bash
python run.py --init-db
```

## Run the tests

```bash
python -m unittest discover -s tests -v
```

Expected result: 9 passing tests.

## Open in Visual Studio

Open `HiloFlightScheduler.sln` in Visual Studio. The solution contains the Python project file `HiloFlightScheduler.pyproj`, with `run.py` as the startup file. If Visual Studio asks for a workload, install the Python development workload. You can also use **File > Open > Folder** on the project root and run the same commands above in the integrated terminal.

## API quick reference

`GET /api/health` returns service status.

`GET /api/students` returns seeded students.

`GET /api/availability?date=2026-06-17&student_id=1` returns real one-hour lesson options for the selected school-local date.

`POST /api/bookings` creates a booking:

```json
{
  "studentId": 1,
  "instructorId": 1,
  "aircraftId": 1,
  "startUtc": "2026-06-17T20:00:00Z"
}
```

`GET /api/bookings?student_id=1` returns active bookings for a student.

`DELETE /api/bookings/1?student_id=1` cancels a booking if it is outside the 12-hour self-service cancellation deadline.

## Data model summary

The core tables are `students`, `instructors`, `aircraft`, `instructor_availability`, `aircraft_availability`, and `bookings`. Availability is modeled as recurring weekly windows using Python weekday numbers, where Monday is `0`. Bookings are stored in UTC, while availability is interpreted in the school timezone, `Pacific/Honolulu`.

The `bookings` table keeps cancelled bookings for auditability. Active conflicts are guarded by partial unique indexes:

- one active booking per instructor per start time;
- one active booking per aircraft per start time;
- one active booking per student per start time.

The service also runs an overlap query before inserting a booking. In this scoped version, lessons are exactly one hour and must start on the hour.

## Useful seeded dates

Because availability is weekly, any future matching weekday works. The tests use Wednesday `2026-06-17`, which includes overlapping instructor availability and both aircraft, making it useful for conflict scenarios.
