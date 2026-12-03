# Asynchronous User Credit Payment Backend

## Overview

A backend service for managing user credit balances and processing
payment requests asynchronously.

## Architecture Decisions

### Technology Stack

-   **Backend:** NestJS
-   **Database:** PostgreSQL
-   **ORM:** Prisma
-   **Message broker:** RabbitMQ
-   **Redis:** Auxiliary use only; PostgreSQL remains the source of
    truth for financial data and payment state.

### Architecture Style

Use a **Modular Monolith**: one codebase with clearly separated modules
and independently runnable application processes (API and background
workers).

### Data and Money

-   Store monetary amounts as integer values in **TOMAN**; do not use
    floating-point types.
-   PostgreSQL is the source of truth for account balances, payment
    requests, transactions, and payment events.
-   Keep an auditable transaction ledger. Balance changes and their
    corresponding ledger records must be committed atomically.
-   A successful payment must produce exactly one debit transaction.
    Failed payments must not deduct funds.

### Payment Submission

-   Payment requests are accepted asynchronously and initially stored as
    `PENDING` or `QUEUED`.
-   The API returns an accepted response; clients can query the payment
    status later.
-   Use an idempotency key to prevent duplicate payment requests.
-   Reusing the same key with the same payload returns the existing
    request; reusing it with a different payload returns a conflict.
-   `reference` represents a business reference, such as an invoice
    number. It is **not unique** and is independent of the idempotency
    key.
-   `description` is optional explanatory text.

### Queueing and Processing

-   RabbitMQ is used to dispatch payment-processing jobs to background
    workers.
-   The MVP does **not** guarantee strict FIFO ordering, either globally
    or per user. It uses normal queue delivery behavior.
-   Concurrent processing is allowed. Database transactions and
    appropriate row-level locking/conditional updates must protect
    balance integrity and prevent double deductions.
-   Queue delivery is treated as **at least once**. Consumers must
    therefore be idempotent.
-   Do not rely on message delivery order as a financial consistency
    mechanism.

### Payment Outcomes and Retries

-   Payment statuses: `PENDING`, `QUEUED`, `PROCESSING`, `SUCCEEDED`,
    and `FAILED`. `CANCELLED` is not part of the MVP.
-   Insufficient balance is a business failure and is not automatically
    retried.
-   Technical/system failures may be retried automatically, up to **5
    retries after the initial attempt** (6 attempts maximum).
-   No manual retry endpoint or workflow is included in the MVP.
-   Retry attempts and significant state changes must be recorded in
    payment event history.
-   Failure simulation supports amount-dependent failure probability and
    special reference patterns (for example, references containing
    `FAIL`) that force a failure.

### Worker Failure and Recovery

-   The MVP does not implement a processing lease or a separate
    lease-recovery mechanism.
-   Payment state changes and financial effects are handled
    transactionally in PostgreSQL.
-   If a worker crashes before the database transaction commits, the
    transaction is rolled back and the message must not be acknowledged,
    allowing redelivery.
-   The consumer must safely handle duplicate message delivery.
-   A durable, separately observable `PROCESSING` state and lease-based
    recovery may be considered in a future iteration.

### Security Scope

-   Authentication and authorization are out of scope for this task.
-   Admin and recharge endpoints must not be exposed publicly in a
    production deployment without proper access control.

## Core Data Concepts

-   **Users:** user records.
-   **Accounts:** per-user credit balance.
-   **Payment Requests:** submitted payment requests and their
    processing status.
-   **Transactions:** append-only credit/debit ledger entries.
-   **Payment Events:** payment lifecycle and retry history.
-   **Outbox Events:** reliable publication of database changes to
    RabbitMQ.

## MVP Scope

The MVP focuses on asynchronous payment submission, account credit
management, safe balance deduction, transaction history, payment event
history, automatic retries for technical failures, and basic admin
reporting.

Strict FIFO processing, lease-based worker recovery,
authentication/authorization, and manual retries are excluded from the
MVP and may be documented as future enhancements.
