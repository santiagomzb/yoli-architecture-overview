# Architecture

This is a public, evidence-based summary of the Yoli implementation. It describes architecture and engineering choices from the private implementation repositories; it is not a third-party security, compliance, or production-scale audit.

## System Shape

Yoli is split across private implementation repositories plus this public overview:

- **Private mobile app source**: Expo Router React Native app for the beta admin workflow.
- **Private backend source**: TypeScript/Node.js Lambda backend, Terraform root, OpenAPI contract, CI/CD, and deployed API test harness.
- **Private architecture notes**: ADRs, domain decisions, release gates, cost caveats, and product boundaries.
- **Public overview repository**: this recruiter-facing architecture and product showcase.

## Component And Connector View

This is the canonical runtime component-and-connector view for Yoli beta. It describes the components that execute, store, or broker behavior, plus the connectors that carry requests, events, files, schedules, provider calls, and operational signals. It is intentionally different from a module/package view or a deployment inventory.

**Purpose**: explain how Yoli handles authenticated building operations, money-sensitive workflows, generated documents, async delivery, scheduled jobs, and observability.

**Scope**: private beta mobile app and AWS backend. The web companion is shown only as a deferred client that must use the same REST API and authorization contract when launched.

```mermaid
flowchart LR
  Operator[Owner, admin, or viewer]
  Recipient[Resident or delivery recipient<br/>no app login]

  subgraph Clients[Client surfaces]
    Mobile[Expo React Native mobile app<br/>primary beta workflow]
    Web[Web companion<br/>deferred, same API contract]
  end

  subgraph Edge[Identity and API edge]
    Cognito[(Amazon Cognito<br/>authentication and JWTs)]
    Api[API Gateway HTTP API<br/>JWT authorizer, throttling, access logs]
    Authz[Authorized handler layer<br/>building scope, role checks, idempotency, correlation]
  end

  subgraph Capabilities[Capability Lambda set]
    Access[Identity, building, and access<br/>profile, memberships, invites, deletion guard]
    Roster[Units and occupancies<br/>people, units, responsible contacts]
    Finance[Financial workflows<br/>charges, schedules, payments, expenses, fines, balances]
    Documents[Documents and reports<br/>receipts, notices, reports, manual delivery attempts]
    Files[Files and previews<br/>upload authorization, compression, signed previews]
    Commands[Command intake<br/>voice/text extraction and reviewed drafts]
    Tasks[Tasks and audit<br/>follow-up tasks and audit event listing]
  end

  Domain[Shared domain modules<br/>business rules, ledger policy, lifecycle state, projections]

  subgraph State[Operational state and artifacts]
    Dynamo[(DynamoDB<br/>operational records, ledger, audit, idempotency, tasks)]
    Storage[(Private S3<br/>evidence, generated documents, reports, compressed files)]
    Config[(SSM Parameter Store<br/>runtime config and SecureString secrets)]
    Preview[CloudFront signed previews<br/>private file and document viewing]
  end

  subgraph Async[Async and scheduled work]
    Queue[[SQS queues<br/>email delivery, file compression, DLQs, passive failures]]
    Worker[Async workers<br/>email delivery, compression, report failure handling, deletion cleanup]
    Schedule[EventBridge Scheduler<br/>monthly charges and report snapshots]
  end

  subgraph Providers[External provider connectors]
    Gmail[Google OAuth and Gmail API<br/>building-authorized sending]
    Parser[Command parsing provider<br/>transcription and structured extraction]
  end

  Obs[CloudWatch and budgets<br/>logs, metrics, alarms, runbooks, cost guardrails]
  Iac[Terraform and CI artifacts<br/>dev1/prod1 provisioning and deploy gates]

  Operator -->|uses| Mobile
  Operator -. planned client .-> Web
  Mobile -->|sign-in and token refresh| Cognito
  Web -. sign-in and token refresh .-> Cognito
  Mobile -->|HTTPS REST, JWT, building scope| Api
  Web -. HTTPS REST, JWT, building scope .-> Api
  Api -->|validated route event| Authz

  Authz --> Access
  Authz --> Roster
  Authz --> Finance
  Authz --> Documents
  Authz --> Files
  Authz --> Commands
  Authz --> Tasks

  Access --> Domain
  Roster --> Domain
  Finance --> Domain
  Documents --> Domain
  Files --> Domain
  Commands --> Domain
  Tasks --> Domain

  Access --> Dynamo
  Roster --> Dynamo
  Finance --> Dynamo
  Documents --> Dynamo
  Files --> Dynamo
  Commands --> Dynamo
  Tasks --> Dynamo

  Documents --> Storage
  Files --> Storage
  Finance --> Storage
  Preview -->|origin access| Storage
  Files -->|issues signed preview URLs| Preview
  Mobile -->|opens signed previews| Preview

  Access --> Config
  Documents --> Config
  Files --> Config
  Commands --> Config

  Documents -->|enqueue delivery jobs| Queue
  Files -->|enqueue compression jobs| Queue
  Queue -->|batch events, retries, DLQ| Worker
  Worker --> Dynamo
  Worker --> Storage
  Worker --> Gmail
  Gmail -->|operational email delivery| Recipient

  Schedule -->|monthly charge generation| Finance
  Schedule -->|report snapshot generation| Documents
  Schedule -->|failure destinations| Queue

  Commands -->|review-gated draft extraction| Parser

  Api --> Obs
  Authz --> Obs
  Finance --> Obs
  Documents --> Obs
  Files --> Obs
  Commands --> Obs
  Worker --> Obs
  Queue --> Obs
  Schedule --> Obs

  Iac -. provisions .-> Cognito
  Iac -. provisions .-> Api
  Iac -. provisions .-> Access
  Iac -. provisions .-> Finance
  Iac -. provisions .-> Dynamo
  Iac -. provisions .-> Storage
  Iac -. provisions .-> Queue
  Iac -. provisions .-> Schedule
  Iac -. provisions .-> Obs
```

### Runtime Component Responsibilities

| Component | Responsibilities | Architectural Notes |
| --- | --- | --- |
| **Expo React Native mobile app** | Primary beta workflow surface for dashboard, access management, roster, charges, payments, expenses, fines, documents, reports, files, and command review. Manages auth session, selected building context, localized UI, native file/audio/share integrations, and client-side cache invalidation. | UI gating improves usability, but it is not trusted as the authorization boundary. All privileged actions are checked again by the backend. |
| **Web companion** | Deferred client surface that must use the same REST API, Cognito identity, building scope, and backend authorization model when launched. | Shown to preserve architectural direction without implying launched parity with the mobile app. |
| **Amazon Cognito** | Authenticates users and issues JWTs consumed by the API. | Cognito proves identity only. Building membership, role, and workflow permissions are application-owned domain decisions. |
| **API Gateway HTTP API** | Provides the public HTTPS API boundary, validates JWTs, routes requests to Lambda entrypoints, applies throttling posture, and emits access logs. | Keeps the client contract stable while allowing backend capabilities to scale and deploy by route group. |
| **Authorized handler layer** | Normalizes Lambda request events, extracts identity/building context, applies role checks, carries idempotency/correlation metadata, and standardizes JSON responses/errors. | Main enforcement boundary between authenticated identity and building-scoped authorization. |
| **Identity, building, and access Lambdas** | Handle user profile, current building selection, building creation, memberships, invitations, access lifecycle, self-revocation guards, and deletion guards. | Access management is deliberately separate from roster data; granting app access does not create a resident, unit, or occupancy. |
| **Roster Lambdas** | Manage units, people, occupancies, responsible contacts, fee overrides, and roster entry onboarding. | Roster records feed charges, notices, delivery contacts, command resolution, and reports. |
| **Financial workflow Lambdas** | Handle charge schedules, charge generation, payment recording/linking, reversals, expenses, fines, warnings, balance adjustments, and ledger-derived projections. | Money-sensitive state is represented through source records, ledger entries, explicit reversals, idempotency, and projections rather than mutable totals. |
| **Documents and reports Lambdas** | Generate receipts, notices, warning notices, accountability reports, protected download references, report snapshots, and manual delivery attempts. | Generated documents are operational records, not tax invoices; source counts and delivery state support auditability. |
| **Files and previews Lambdas** | Issue upload authorization, validate file metadata, coordinate compression, persist artifact metadata, and issue signed preview URLs. | Clients do not receive direct AWS credentials. Private preview delivery is mediated through backend-issued signed access. |
| **Command intake Lambda** | Converts voice/text input into structured draft actions, resolves known building context, and requires admin review before mutation. | The command parser is assistive. It does not autonomously create final financial or operational records. |
| **Tasks and audit Lambdas** | Expose standalone/follow-up task workflows and building-scoped audit event listing. | Keeps workflow follow-up and traceability visible without coupling every screen to raw log inspection. |
| **Shared domain modules** | Own business rules for roles, ledger policy, charge/payment/fine/expense lifecycle, document source selection, projection freshness, command validation, and money formatting. | Domain logic stays testable without AWS adapters and is reused across route handlers. |
| **DynamoDB tables** | Store operational records, ledger entries, audit events, idempotency keys, tasks, reports, memberships, and document metadata. | Operational source of truth; conditional writes and idempotency records reduce duplicate mutations. |
| **Private S3 storage** | Stores evidence, generated documents, report artifacts, compressed files, and intermediate artifacts. | Buckets stay private with public access blocked. |
| **CloudFront signed previews** | Serves private file/document previews through signed delivery paths issued by the backend. | Keeps repeated file reads off Lambda/API Gateway while avoiding public object URLs and direct client AWS credentials. |
| **SSM Parameter Store** | Holds runtime configuration and server-side secrets such as provider credentials and signing material. | Sensitive values stay outside the mobile bundle, repositories, Terraform state where applicable, and Lambda plaintext configuration. |
| **SQS queues and DLQs** | Buffer document delivery, file compression, and failure records for retry and operator review. | Queues isolate slow/provider-dependent work from synchronous user requests. DLQs make terminal failures inspectable. |
| **Async workers** | Process email delivery, file compression, report failure handling, and building deletion cleanup; update source records with status and audit-safe IDs. | Workers are designed around retry, idempotency, partial batch handling, and runbook-based recovery. |
| **EventBridge Scheduler** | Triggers monthly charge generation and report snapshot generation without requiring a user session. | Scheduled failures are routed to failure destinations rather than being silently discarded. |
| **Google OAuth and Gmail API** | Connects a building-authorized Gmail account and sends operational documents. | Gmail is an external side-effect provider, not the source of truth; delivery outcomes are recorded by Yoli. |
| **Command parsing provider** | Performs transcription and structured draft extraction for command intake. | Provider output is treated as a proposal requiring review, validation, and confirmation. |
| **CloudWatch and budgets** | Capture access logs, structured Lambda/worker logs, metrics, selected alarms, DLQ visibility, runbook diagnostics, and cost guardrails. | Observability is intentionally cost-aware for beta while preserving correlation IDs and safe operator fields. |
| **Terraform and CI artifacts** | Build Lambda bundles, provision AWS resources, configure `dev1`/`prod1`, manage remote state, and gate plan/apply workflows. | Infrastructure is repeatable and environment-scoped; application artifacts and infrastructure state changes remain controlled. |

### Connector Responsibilities

| Connector | Carries | Responsibility |
| --- | --- | --- |
| **Client to Cognito** | Sign-in, refresh, and JWT acquisition. | Establish identity without encoding building authorization into the identity provider. |
| **Client to API Gateway** | HTTPS REST requests with JWT, building scope, locale, idempotency, and correlation context. | Keep user workflows synchronous where immediate feedback matters, while preserving traceability for mutations. |
| **API Gateway to authorized handler** | Validated route events, path/query/body data, and JWT claims. | Separate edge authentication/routing from domain authorization and business rules. |
| **Authorized handler to capability Lambdas** | Normalized command/query objects with principal, building, role, idempotency, and correlation metadata. | Enforce membership and role policy before business logic runs. |
| **Capability Lambdas to domain modules** | Validated business commands and queries. | Keep handlers thin and keep business rules testable outside AWS. |
| **Capability Lambdas to DynamoDB** | Source records, ledger entries, audit events, idempotency records, tasks, reports, memberships, and projections. | Persist durable state with conditional writes, source IDs, and explicit correction/reversal behavior. |
| **Capability Lambdas/workers to S3** | Evidence files, generated documents, report artifacts, compressed files, and intermediate artifacts. | Keep files private and record metadata/status in DynamoDB. |
| **Files Lambda to CloudFront** | Signed preview/download URLs. | Enable private preview delivery without direct S3 access or public object URLs. |
| **Capability Lambdas to SSM** | Runtime config and server-side secrets. | Keep provider credentials and signing material out of clients and public configuration. |
| **Capability Lambdas to SQS to workers** | Delivery, compression, and background job messages. | Decouple user-facing requests from slow side effects, retries, provider failures, and DLQ recovery. |
| **EventBridge to financial/document workflows** | Time-based monthly charge and report snapshot invocations. | Run recurring building operations without depending on a user session or mobile client availability. |
| **Workers to Gmail** | Operational document delivery requests and provider responses. | Treat delivery as an auditable side effect with status records, failure capture, and replay guidance. |
| **Command Lambda to parsing provider** | Audio/text command payloads and structured draft responses. | Produce assistive drafts only; final financial or operational mutations still require admin review and confirmation. |
| **Runtime to CloudWatch** | Structured logs, access logs, metrics, alarms, DLQ signals, and safe diagnostic fields. | Support incident diagnosis while avoiding sensitive raw payloads in logs or public notes. |
| **Terraform/CI to AWS runtime** | Lambda artifacts, Terraform plans/applies, environment configuration, and remote state updates. | Keep provisioning repeatable across `dev1` and `prod1` while preserving deployment gates. |

### Quality Attributes Supported By The View

| Quality Attribute | Architectural Tactics In This View |
| --- | --- |
| **Security** | Cognito handles identity; backend handlers enforce building membership and role checks; S3 remains private; CloudFront preview URLs are signed; secrets stay server-side; provider connectors are isolated from the mobile bundle. |
| **Auditability** | Mutations flow through authorized handlers, source records, ledger entries, audit events, delivery attempts, report source counts, idempotency records, and correlation IDs. |
| **Reliability** | Slow side effects move through SQS workers, retries, partial batch responses, DLQs, scheduled failure destinations, and operator runbooks instead of blocking user-facing requests. |
| **Scalability** | API route groups, Lambda capabilities, DynamoDB tables, queues, workers, CDN-backed previews, and scheduled workflows can scale independently before introducing heavier infrastructure. |
| **Maintainability** | Route handlers, domain modules, AWS adapters, Terraform resources, OpenAPI contracts, tests, and ADRs are separated by business capability. |
| **Deployability** | Terraform provisions repeatable `dev1` and `prod1` environments, while CI-produced Lambda artifacts and plan/apply gates keep application delivery separate from infrastructure state changes. |
| **Cost Control** | Serverless services, DynamoDB on-demand capacity, signed CDN previews, selective alarms, and beta-appropriate observability reduce fixed cost while preserving operational recovery paths. |

## Product Boundary

Yoli records operational facts confirmed by building administrators. It should not be described as payment infrastructure, bank reconciliation, DIAN electronic invoicing, tenant self-service login, autonomous AI finance, or audited compliance software.

## Backend And Cloud

The backend uses an AWS serverless baseline:

- API Gateway HTTP API v2 with JWT authorization.
- Lambda functions bundled from TypeScript entrypoints.
- DynamoDB on-demand tables for operational records, audit events, ledger entries, idempotency keys, tasks, reports, memberships, and documents.
- S3 private file/document storage with Block Public Access and encryption.
- CloudFront signed private preview delivery for protected files and documents.
- SSM Parameter Store for runtime configuration and server-side secrets.
- SQS queues and DLQs for async delivery, compression, report, and background work.
- EventBridge Scheduler for scheduled jobs.
- Cognito for authentication.
- CloudWatch logs, access logs, alarms, and budget-conscious observability.

Backend handlers enforce building membership and role checks after JWT authentication. Cognito proves identity; Yoli decides whether that identity can act inside a specific building.

## Access Model

Yoli uses app-owned building memberships:

- **Owner**: highest building authority; can manage access and privileged building settings.
- **Admin**: can run operational workflows such as payments, expenses, fines, documents, and reports.
- **Viewer**: read-only access to allowed building records.

This authorization model is mirrored in mobile UI gating, but the backend remains the enforcement boundary. Access management is deliberately separate from roster data: app access does not automatically create or remove residents, units, or occupancies.

## Financial Model

Yoli uses a ledger-derived model for money-sensitive operations:

- monthly charge generation,
- admin-confirmed payments,
- fine payments,
- expenses,
- cash adjustments,
- reversals and corrections,
- source record IDs,
- idempotency keys,
- audit events,
- building and unit balance projections.

The implementation favors append-only records and explicit correction flows. Balances and reports are projections from source records and ledger movements, not manually edited totals.

## Domain Workflows

- **Charges**: generated per unit/period with safeguards against duplicate regeneration.
- **Payments**: recorded after admin verification; not processed through Yoli.
- **Expenses**: vendor/category/date/evidence records that affect building balance.
- **Warnings and fines**: warning notices can be updated, dismissed, or converted into issued fines; fines then move through lifecycle states.
- **Documents and reports**: operational documents are generated from source records with explicit non-tax wording.
- **Command intake**: voice/text commands create reviewable drafts; final mutation requires admin confirmation.

## Mobile Architecture

The mobile app is the primary client:

- Expo Router for route-based navigation.
- React Native native development build.
- TanStack Query for server state.
- Amplify/Cognito for authentication.
- REST API client that attaches auth, building scope, locale, idempotency, and correlation context.
- Spanish-first i18n with English coverage where translated.
- Native integrations for notifications, file/document selection, sharing, audio capture, and local preferences.

## IaC And Deployability

Infrastructure is managed from a single Terraform root with environment-specific variables for `dev1` and `prod1`.

The delivery flow is designed around:

- `pnpm` install/lint/test/build,
- Lambda artifact handoff from CI,
- manual Terraform plan/apply gates,
- remote Terraform state initialization,
- environment-specific outputs consumed by mobile configuration,
- server-side secret provisioning for values not managed directly in Terraform,
- guarded destroy workflow.

Expo public configuration is treated as public bundle data only. Private credentials stay server-side in secret stores or protected CI settings.

## Quality Properties

- **Auditability**: immutable ledger entries, audit events, source IDs, delivery attempts, generated report source counts, and review-gated command submission.
- **Security posture**: JWT-protected APIs, backend role checks, server-side secrets, private S3 storage, protected file delivery, and least-privilege IAM patterns.
- **Reliability**: idempotency keys, queues, DLQs, scheduled jobs, retryable async work, and runbooks for delivery/report operations.
- **Maintainability**: separated Lambda entrypoints, domain logic, infrastructure adapters, shared contracts, OpenAPI documentation, ADRs, and release gates.
- **Scalability posture**: beta-scale serverless architecture that can scale by function, table, queue, and workflow boundary before adding heavier infrastructure.
- **Cost control**: serverless baseline, DynamoDB on-demand, selective metrics, access logs, alarms, and budget-aware CloudWatch usage.
- **Deployability**: repeatable Terraform environments, CI artifacts, plan/apply controls, and mobile config generated from backend outputs.

## Caveats

- Screenshots are from Development build v1.0 / beta.
- The web companion is not presented as implemented.
- Meeting proceedings and richer collaboration are planned/deferred, not launched.
- Cost numbers in private architecture notes are estimates, not spend proof.
- Security claims are implementation evidence, not third-party audit certification.
- Yoli should not be described as DIAN-compliant invoicing, payment processing, bank reconciliation, tenant login, or autonomous AI writes.
