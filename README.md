# Yoli Architecture Overview

Yoli is a mobile-first administration tool for small residential buildings in Colombia. It helps owners and administrators manage units, occupancies, building access, monthly administration charges, admin-confirmed payments, receipts, notices, warnings, fines, expenses, balance movements, accountability reports, and reviewed voice/text commands.

This repository is the public overview for the broader Yoli project. The implementation source for the mobile app, backend, and internal architecture notes is private; this repo is intentionally written as a recruiter-friendly product and architecture case study.

Screenshots were captured from **Development build v1.0 / beta** using seeded demo data from the **Yoli Command Intake Simulator** building. The beta surface, wording, and data model may change.

Yoli is not a payment processor, bank integration, DIAN electronic invoicing system, tenant portal, or autonomous AI finance agent. The core rule is simple: Yoli records reviewed, admin-confirmed facts and keeps an auditable operational trail.

## What Was Built

- **Expo React Native mobile app** for the private beta administration workflow.
- **AWS serverless backend** using API Gateway, Lambda, DynamoDB, S3, SQS, EventBridge, Cognito, CloudWatch, and Terraform.
- **App-owned building access model** with owner, admin, and viewer roles enforced beyond Cognito authentication.
- **Ledger-derived financial model** for charges, payments, expenses, fines, adjustments, reversals, and balance projections.
- **Operational document workflows** for receipts, notices, warning notices, reports, delivery records, and Gmail-based sending.
- **Review-gated command intake** where voice/text commands become structured drafts but require admin confirmation.
- **Deployability and IaC workflows** for environment-specific Terraform state, CI artifacts, manual plan/apply gates, and server-side secrets.

## Product Screens

| Dashboard | Payment Review | Access Management |
| --- | --- | --- |
| <img src="media/showcase/01-simulation-dashboard.png" alt="Yoli dashboard" width="230"> | <img src="media/showcase/02-payments-period-review.png" alt="Payment period review" width="230"> | <img src="media/showcase/10-access-management.png" alt="Access management" width="230"> |

| Admin Charges | Expenses | Balance |
| --- | --- | --- |
| <img src="media/showcase/15-admin-fee-charges.png" alt="Administration fee charges" width="230"> | <img src="media/showcase/11-expenses.png" alt="Expenses" width="230"> | <img src="media/showcase/13-balance-ledger.png" alt="Ledger-derived balance" width="230"> |

| Fines | Warning Notices | Reports |
| --- | --- | --- |
| <img src="media/showcase/12-fines-lifecycle.png" alt="Fines lifecycle" width="230"> | <img src="media/showcase/16-warning-notices.png" alt="Warning notices" width="230"> | <img src="media/showcase/14-reports-accountability.png" alt="Accountability reports" width="230"> |

## Core Features

- **Building operations dashboard**: derived balance, base fee, payment coverage, outstanding charges, collected cash, expenses, fines, and operational health.
- **Roles and access management**: owner/admin/viewer hierarchy, pending invitations, active access, and backend-enforced building membership.
- **Monthly charge generation**: unit-based administration fee charges with missing-unit detection, regeneration without duplicate charges, search, and payment-linking support.
- **Payments and ledger workflows**: period review, pending units, payment recording, reversals, adjustments, source references, and audit-friendly ledger entries.
- **Warnings and fines**: pre-fine warning notices, proposed fines, conversion/dismissal workflow, fine lifecycle states, evidence, and traceability.
- **Expenses and planning**: vendors, categories, references, evidence state, recurring service lists, planned one-off expenses, and balance impact.
- **Receipts, notices, reports, and delivery**: operational documents, Gmail connection state, delivery records, generated accountability reports, and explicit non-DIAN wording.
- **Command intake**: assistive voice/text parsing into reviewed drafts with confidence, locale, resolved fields, and mandatory admin approval.

See [features.md](features.md) for the screenshot walkthrough.

## Architecture Highlights

- **Component-and-connector view** documenting runtime components, connectors, responsibilities, and quality-property implications.
- **Serverless baseline** for low fixed cost and small-team operability.
- **Terraform-managed `dev1` and `prod1` environments** with remote state and guarded plan/apply workflows.
- **Cognito for identity, application-owned authorization for buildings** so membership and role decisions stay in the domain model.
- **Append-only ledger** so money-sensitive state is derived from source events instead of mutable totals.
- **Idempotency, audit events, source IDs, and explicit reversals** for traceability and duplicate-action resistance.
- **Async reliability** with queues, DLQs, scheduled jobs, runbooks, logs, alarms, and budget-conscious observability.
- **Public mobile configuration only** in Expo; backend secrets stay server-side in secret stores or protected CI settings.

See [architecture.md](architecture.md#component-and-connector-view) for the component-and-connector view, responsibilities, and engineering details.

## Additional Reading

- [features.md](features.md): main product workflows with screenshots.
- [architecture.md](architecture.md): cloud, IaC, security, reliability, scalability, and caveats.
- [roadmap.md](roadmap.md): planned features grouped from current open private mobile issues, without private links.

## Public Boundary

Only this overview repository is intended to be public. The mobile app, backend, and internal architecture repositories are private implementation evidence and are not linked here.
