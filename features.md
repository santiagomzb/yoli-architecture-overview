# Feature Walkthrough

Screens were captured from **Development build v1.0 / beta** using seeded demo data from the `Yoli Command Intake Simulator` building. Some names, units, and records are demo fixtures. Exact UI, copy, and data shape may change before a public release.

## Main Product Features

### 1. Building Dashboard

![Dashboard](media/showcase/01-simulation-dashboard.png)

The dashboard gives an administrator a building-level operating view: current balance, monthly fee settings, payment coverage, outstanding charges, collected cash, expenses, and fines. The key architecture point is that balances are derived from ledger records rather than hand-edited totals.

### 2. Roles And Access Management

![Access management](media/showcase/10-access-management.png)

Yoli separates app identity from building authorization. Cognito authenticates users, while Yoli owns building membership, pending invitations, and role hierarchy. Owners and admins can invite/revoke access; viewers are read-only. This is one of the most important system-design choices because every building-scoped API still checks membership and role server-side.

### 3. Units And Occupancies

![Units and occupancies](media/showcase/09-building-members.png)

The roster models the building as units, responsible people, and occupancy dates. This supports monthly charge generation, notices, receipts, fines, and historical responsibility snapshots.

### 4. Administration Fee Charges

![Administration fee charges](media/showcase/15-admin-fee-charges.png)

Administration fee charges are generated per unit and period. The screen shows automatic scheduling, manual regeneration, missing-charge detection, and search. The regeneration workflow is designed to create only missing charges rather than duplicating existing period charges.

### 5. Period Payment Review

![Period review](media/showcase/02-payments-period-review.png)

The period review flow helps admins inspect one month and nearby periods. The demo April 2026 data shows partial payment coverage, pending units, and outstanding COP amounts. Yoli records admin-confirmed payment facts; it does not initiate transfers or reconcile bank accounts.

### 6. Expenses

![Expenses](media/showcase/11-expenses.png)

Expenses are first-class operational records with vendors, categories, references, dates, evidence state, and ledger impact. The screen also exposes recurring service lists and planned one-off expense workflows.

### 7. Ledger-Derived Balance

![Balance](media/showcase/13-balance-ledger.png)

The balance screen summarizes period movements from source records: resident payments, fine payments, expenses, cash adjustments, net movement, and matching ledger movements. This keeps reporting and operational balance tied to traceable records.

### 8. Fines Lifecycle

![Fines lifecycle](media/showcase/12-fines-lifecycle.png)

Fines include statuses such as draft, issued, overdue, disputed, waived, and paid. Records carry unit/person context, references, amounts, evidence hooks, and lifecycle state.

### 9. Warning Notices

![Warning notices](media/showcase/16-warning-notices.png)

Warning notices are pre-fine operational records. They can carry a proposed fine, remain open, be dismissed, or be converted into an issued fine. This avoids forcing every incident directly into a penalty while preserving traceability.

### 10. Receipts, Notices, Documents, And Delivery

![Receipts and notices](media/showcase/07-receipts-notices-documents.png)

Yoli supports operational documents such as receipts, payment notices, warning notices, reports, deliveries, and Gmail-based sending. The product intentionally avoids DIAN electronic invoice claims. These are operational records, not tax invoices.

### 11. Accountability Reports

![Reports](media/showcase/14-reports-accountability.png)

Reports are generated for periods from source records. The demo June report records the generation date and source count, and the app includes explicit wording that the document is operational, not an electronic invoice or DIAN-validated tax document.

### 12. Review-Gated Command Intake

![Command review](media/showcase/06-command-review-example.png)

Voice and typed commands are assistive input methods. A command can become a structured draft with resolved fields, confidence, locale, source, and proposed action, but the admin reviews the result before anything is submitted.

## Supporting Development Screens

![Command intake](media/showcase/04-command-intake.png)

The development build includes a command intake and simulation surface used to validate structured command behavior. It is useful as implementation evidence, but polished public marketing should focus on review screens rather than internal simulator details.
