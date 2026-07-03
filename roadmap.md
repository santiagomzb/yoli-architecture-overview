# Roadmap

Roadmap items are grouped from open issues in the private mobile app repository, checked on **July 3, 2026**. Issue numbers are included for traceability, but private repository links are intentionally omitted.

These are planned items, not current launch claims.

## Near-Term Quality

- **#51 General Optimizations and Stability improvements**: prevent double-tap navigation/actions, reduce duplicate resource creation, and improve stability.
- **#54 [QoL] Improvements vol.1**: improve native feel, haptics, loading/error feedback, autofocus, press states, spacing, and visual consistency.

## Access And Identity

- **#31 [Tech Debt] Access management email invitations**: improve invite delivery, token handling, deep-link acceptance, first-login invitation flow, and token validity handling.
- **#46 Evaluate Google sign-in through Cognito Hosted UI after Gmail delivery v1**: evaluate Google sign-in while keeping Gmail sending separate from app identity.

## Meetings And Collaboration

- **#10 [AFK] Meeting archive and proceeding detail**: searchable meeting archive, proceedings, decisions, attachments, sync state, and linked action summaries.
- **#13 [AFK] Markdown editor with encrypted drafts, sync, and conflicts**: secure local drafts, edit/preview mode, attachments, autosync, and conflict handling without silent overwrite.
- **#16 [AFK] Action item creation, completion, and detail**: meeting/manual task creation, segmented action lists, completion flow, owner/due-date/status detail, and related records.

## Evidence And Media

- **#48 [Tech Debt] Allow videos media to be passed as evidence**: allow video attachments as evidence for payments, fines, warnings, expenses, and related workflows.

## Release Readiness

- **#19 [AFK] Maestro E2E suite for launched workflows**: mobile E2E coverage for login, membership discovery, building creation/selection, dashboard, charges, payments, notices, receipts, fines, expenses, balance, reports, access lifecycle, settings, and command review.

## Roadmap Themes

- Make the beta harder to misuse through duplicate-tap protection, stronger loading states, and clearer error handling.
- Mature building access lifecycle from token/paste flow toward safer email and deep-link invitation handling.
- Keep identity boundaries explicit: Cognito user identity, Gmail sender connection, and building membership are separate concepts.
- Add richer meeting/action workflows after the launched finance/document/admin surfaces are stable.
- Expand evidence handling without leaking sensitive media or logs.
- Treat E2E coverage as a release gate, especially for role-gated workflows and money-sensitive mutations.
