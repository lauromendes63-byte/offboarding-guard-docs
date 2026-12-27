# Privacy Policy — Offboarding Guard for Jira Cloud

**Effective Date:** December 27, 2026  
**Developer:** Lauro Dev (`lauromendes63@gmail.com`)

## 1. Zero External Data Collection ("Runs on Atlassian")
Offboarding Guard for Jira Cloud is built 100% natively on the **Atlassian Forge** platform.
- **No external servers:** The app does not send, store, or process Jira data on any third-party or developer-owned servers.
- **Zero external network egress:** `permissions.external` is not declared in `manifest.yml`. All API requests remain strictly inside your Atlassian Cloud tenant boundary.

## 2. Authorization & Data Accessed
Every backend operation verifies Jira Administrator permission (`ADMINISTER`) server-side using the logged-in user's own `asUser()` context. The app accesses only the Jira Cloud REST API v3 resources required for offboarding governance:
- User display names, Atlassian Account IDs, email addresses (when visible), and active/inactive status;
- Unresolved issues assigned to target users, saved filters, dashboards, project leads, component leads, and direct Project Role memberships.

## 3. Tenant-Isolated Storage & Retention (No Personal Data Stored)
Offboarding Guard does **not** persist personal data (such as names, email addresses, usernames, or profile pictures) in any storage layer. Display names are resolved live in memory from Jira Cloud REST APIs during active admin sessions only.

Only the following non-personal / AccountID-only governance records are stored inside **Atlassian Forge Key-Value Storage (KVS)** within your Atlassian tenant:
- Up to 50 recent audit & pre-change rollback snapshots (timestamp, Atlassian `accountId` references only, Jira entity IDs, counts, and optional admin ticket reference);
- Administrator-configured Safety Guardrails (max batch size, protected project keys, audit-note policy);
- Last standard scan summary counts for drift detection.

Uninstalling the app immediately revokes access, and Atlassian manages tenant storage lifecycle under Atlassian Cloud data residency and retention policies.

## 4. Support & Contact
For support, security reviews, or privacy questions, contact: `lauromendes63@gmail.com`.
