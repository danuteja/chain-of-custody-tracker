# Chain-of-Custody Tracker - case study

A student prototype for tracking physical and digital evidence through an
append-only custody log. This page is the case study: what it does, what its
integrity checks look for, what it does not claim, and how it was tested. The
source code is not published.

## What it does

- Evidence registration by an Investigator: the uploaded file is hashed with
  SHA-256 as it is written, and the label printed for the item carries only an
  opaque code, never the description, the collector or the location.
- Custody events: a two-step handover that the named receiver has to confirm,
  plus returns, location updates and corrections.
- Append-only log: no part of the app updates or deletes a custody event.
  Corrections are added as new events that point at the entry they correct, so
  both stay visible.
- Read-only verification: reports PASS or FAIL, names the first entry where the
  checks stop matching, and never repairs anything.
- Checkpoint export: a supervisor can export a manifest of the log that records
  who exported it, so a later verification can compare against a record kept
  outside the application.

## Roles

Investigator, Analyst, Supervisor, and a read-only Auditor. Every protected
route checks the role on the server; the interface only hides what the server
already refuses. Users cannot change their own role, and the database rejects
any role outside the four.

## What the integrity checks look for

Each event is chained to the one before it and carries a hash of its own
contents. Verification recomputes those hashes and compares them with what is
stored, checks that the chain is continuous and in order, checks that each
status change was a legal one, and compares the stored hash of the evidence
file with the file itself. The result is a plain PASS or FAIL with the entry
where it stopped, which is what an examiner would need to read.

## What the tests cover

107 automated tests across the four phases, all passing on the version
described here. They cover sign-in and lockout, server-side role enforcement,
file handling, hashing, chain verification, repeated submissions, blocked
invalid status changes, corrections, and comparison against an exported
checkpoint.

## Limits

1. The integrity checks can only report what they can see inside the
   application's own database. They are not proof against someone who controls
   that database itself; that is exactly why the checkpoint export exists, and
   it only helps when the exported manifest is kept somewhere else.
2. Checkpoint "signing" records which supervisor exported a manifest. It is a
   stated identity, not a cryptographic signature.
3. Login rate limiting is kept in memory and is not production-grade.
4. Secure cookies require HTTPS in deployment.
5. This is a prototype. It is not certified to ISO 27037 or ISO 17025 and it is
   not CJIS compliant.

## How this was built

The initial code for each phase was written with an AI assistant (Instinct),
working from a design document and a build plan the author wrote. The author
ran the application on his own laptop, created the four role accounts and used
it for demos. The code has not been independently audited, and this is a
student prototype, not a certified forensic evidence system.
