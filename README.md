# LeaveFlow · Balance & Accrual Service

**Ledger-based leave balances for the LeaveFlow leave-management system: event-driven, idempotent and fully auditable.**

![Node.js](https://img.shields.io/badge/Node.js-20-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS-Lambda%20%7C%20SQS%20%7C%20EventBridge-FF9900?logo=amazonaws&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-4169E1?logo=postgresql&logoColor=white)
![Tests](https://img.shields.io/badge/tests-99%20passing-00ED64)

<p align="center">
  <img src="docs/balance-flow.svg" alt="Animated diagram: request events travel through EventBridge and SQS to the balance Lambda, which holds, deducts and refunds days on the ledger" width="100%">
</p>

This service owns every leave balance in LeaveFlow. It never edits a balance in place: every change is an **append-only ledger entry**, so the current balance is always the sum of its history, and every number can be explained.

> Part of [LeaveFlow](https://github.com/seifeldeendev/LeaveFlow), a university cloud-computing project built as three independently owned services. This repository holds the Balance & Accrual service on its own.

---

## Table of contents

- [Features](#features)
- [How it works](#how-it-works)
- [API](#api)
- [Events](#events)
- [Data model](#data-model)
- [Security](#security)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Testing](#testing)
- [Deployment](#deployment)

---

## Features

- **Append-only ledger.** Accruals, deductions, refunds, adjustments and opening balances are all entries; nothing is overwritten.
- **Holds while a request is pending.** Submitted days are reserved, so an employee can't book the same days twice.
- **Exactly-once effects on at-least-once delivery.** Each event is recorded in `processed_events`, and the database allows at most one deduction and one refund per request.
- **Accrual runs.** Monthly Annual accrual, the yearly Casual grant, and year-end carry-over with a cap and expiry. Runs are idempotent per period.
- **HR adjustments.** Bounded to ±10 days, need a written reason, and are audited with who made them.
- **Balance projection.** The Leave Request service asks for the available balance before a request is accepted.
- **Audit log.** Every change records the actor, the reason and the source event.

---

## How it works

```mermaid
sequenceDiagram
    autonumber
    participant R as Leave Request service
    participant A as Approval service
    participant B as EventBridge
    participant Q as SQS balances-inbox
    participant L as balance-projection-fn
    participant D as PostgreSQL

    R->>L: projection (available balance?)
    L-->>R: available days
    R->>B: request.submitted
    B->>Q: deliver
    Q->>L: batch
    L->>D: insert hold (pending_holds)
    A->>B: request.approved
    B->>Q: deliver
    Q->>L: batch
    L->>D: release hold + Deduction entry
    Note over L,D: A repeated event is found in processed_events and changes nothing
```

| Event | Effect on the balance |
|---|---|
| `request.submitted` | Places a hold for the working days |
| `request.approved` | Releases the hold and writes a **Deduction** |
| `request.rejected` | Releases the hold |
| `request.cancelled` (pending) | Releases the hold |
| `request.cancelled` (approved) | Writes a **Refund**, only if a deduction exists |

Only **Annual** and **Casual** leave affect balances. **Sick** and **Unpaid** leave are tracked but never deducted.

`available = balance − held`

---

## API

All routes need a Cognito ID token (`Authorization: Bearer <token>`). HR routes also need the `HRAdmin` group and a confirmed authenticator (TOTP) enrolment.

| Method | Path | Who | Purpose |
|---|---|---|---|
| `GET` | `/health` | Public | Health and database check |
| `GET` | `/balances/me` | Employee | My balances per leave type |
| `GET` | `/balances/me/ledger` | Employee | My ledger history |
| `GET` | `/balances` | HR | All employees' balances |
| `POST` | `/balances/:id/adjustments` | HR | Adjust a balance (±10 days, reason required) |
| `GET` | `/balances/:id/ledger` | HR | One employee's ledger |
| `GET` | `/accrual-runs` | HR | List accrual runs |
| `POST` | `/accrual-runs` | HR | Run the monthly accrual (`{ "month": "YYYY-MM" }`) |
| `POST` | `/accrual-runs/casual-grant` | HR | Grant the yearly Casual allowance |
| `POST` | `/accrual-runs/year-end` | HR | Carry over (capped) and expire balances |
| `GET` | `/accrual-runs/:month/details` | HR | Per-employee results of a run |
| `POST` | `/accrual-runs/projection` | HR | Balance projection |

The Leave Request service also invokes the Lambda directly with `{ employeeId, leaveType, … }` to get a projection, without going through HTTP.

---

## Events

The service accepts only these sources and types. Anything else, or any event with missing or invalid fields, is rejected and logged.

| Source | Detail types |
|---|---|
| `leaveflow.requests` | `request.submitted`, `request.cancelled` |
| `leaveflow.approvals` | `request.approved`, `request.rejected` |
| `leaveflow.requests`, `leaveflow.approvals` | `audit` (through the separate `audit-inbox` queue) |

Required fields: `eventId` and `requestId` (UUIDs), `employeeId`, `leaveType`, `startDate` and `endDate` (ISO dates), and `workingDays` (1–30). Audit events need `eventId` (UUID), `actor`, `action`, `service` and `at` (a timestamp), and are written to `audit_log` once per `eventId`.

Messages that keep failing go to a dead-letter queue (one per inbox), each with a CloudWatch alarm.

---

## Data model

| Table / view | Purpose |
|---|---|
| `ledger_entries` | Append-only entries: `Accrual`, `Deduction`, `Refund`, `Adjustment`, `Opening` |
| `pending_holds` | Days reserved by requests that are still pending |
| `processed_events` | Event IDs already applied (idempotency) |
| `accrual_runs` | One row per period and kind of run |
| `audit_log` | Who changed what, when and why |
| `balances` (view) | Sum of the ledger per employee and leave type |

Unique indexes allow **one Deduction and one Refund per request**, so even a bug or a replayed event cannot charge or refund twice.

Policy numbers (monthly accrual, carry-over cap, yearly Casual grant) are read from SSM Parameter Store under `/leaveflow/balances/`.

---

## Security

- **Token verification in the Lambda:** signature (JWKS), issuer, audience, expiry and token type.
- **Privileged MFA:** the HR role is honoured only after the server confirms the user has enrolled an authenticator. If that check cannot be made, access is denied.
- **Least-privilege database role:** the service runs as `balances_app`, which has no DDL, no `TRUNCATE` and no access to other services' databases. The grants are in `db/003_least_privilege_live_schema.sql`, and `db/verify_least_privilege.sql` checks them read-only.
- **Secrets:** the database URL is read from Secrets Manager at runtime. Lambda environment variables hold only names.
- **Log redaction:** credentials and tokens are masked before a log line is written.
- **Monitoring:** CloudWatch metric filters and alarms on `ACCESS_DENIED` spikes and on dead-letter-queue depth.

---

## Project structure

```text
.
├── src/
│   ├── app.js              Express app (CORS, routes, errors)
│   ├── handler.js          Lambda entry: HTTP, SQS batches, direct projection calls
│   ├── local.js            Local development server
│   ├── routes/             employee-balances, hr-balances, accrual-runs
│   ├── services/           ledger, holds, accrual, yearly, projection, policy
│   ├── events/             event consumer and audit consumer
│   └── lib/                auth (JWT + MFA), config, db, secrets, log, errors
├── db/                     schema, grants, least-privilege verification, migrate
├── deploy/                 deploy.ps1 and IAM policies
├── scripts/                demo users, schema inspection
├── tests/                  unit tests, in-memory SQL double, isolated SQS test
└── docs/                   diagrams
```

---

## Getting started

**Requirements:** Node.js 20+, and a PostgreSQL database (Neon was used).

```bash
git clone https://github.com/seifeldeendev/leaveflow-balance-service.git
cd leaveflow-balance-service
npm ci
cp .env.example .env        # then fill in DATABASE_URL and the Cognito settings
node db/migrate.mjs         # create the schema
node src/local.js           # start the API locally
```

Never commit `.env`; it is listed in `.gitignore`.

---

## Testing

```bash
npm test
```

99 unit and route tests run against an in-memory SQL double and a local JWKS, so no database or AWS account is needed. They cover:
- ledger and hold maths;
- event validation and idempotency;
- cancellation and refund rules;
- accrual runs and year end;
- HR adjustments;
- token verification;
- MFA enforcement;
- log redaction.

`tests/isolated/sqs-dlq.isolated.mjs` checks dead-letter routing against disposable SQS queues, which it deletes afterwards.

---

## Deployment

`deploy/deploy.ps1` deploys to Floci, a local AWS-compatible emulator, using the `leaveflow-floci` AWS CLI profile. It creates:
- the Lambda function;
- the HTTP API;
- the SQS inbox and its dead-letter queue;
- the EventBridge rules;
- the secret and SSM parameters;
- the CloudWatch metric filters and alarms.

The script reads the Cognito settings created by the LeaveFlow Leave Request service (`../leave-request-service/deploy/cognito-outputs.json`), so a full deployment runs from inside the main LeaveFlow repository.

---

<p align="center">Built by <a href="https://github.com/seifeldeendev">@seifeldeendev</a> as part of LeaveFlow.</p>
