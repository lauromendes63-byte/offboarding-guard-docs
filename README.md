# Offboarding Guard for Jira Cloud

**Runs on Atlassian (100% Native Forge · Zero External Servers · 1-Click Rollback)**

When an employee leaves your organization and their Atlassian account is deactivated, Jira leaves behind orphaned open issues, shared filters, dashboards, project leads, component leads, and direct project role grants — and Jira's native admin search does not even autocomplete deactivated accounts.

**Offboarding Guard** solves the entire IT offboarding and pre-offboarding lifecycle safely inside Jira Administration, with **pre-change snapshots and 1-click rollback** in case an administrator transfers items to the wrong person.

## Key Capabilities
- **Automatic Deactivated-User Audit:** Scans Jira Cloud for all inactive Atlassian accounts and maps every orphaned issue, saved filter, dashboard, project lead, component lead, and direct Project Role grant.
- **Pre-Offboarding Impact Check:** Inspect any *active* employee's complete footprint before deactivating their account in Okta / Atlassian Guard.
- **Selective Dry-Run & Bulk Remediation:** Search, filter by category or risk, pick individual items with checkboxes, preview exact impact in a Dry-Run modal, and transfer ownership or revoke direct role grants in one click.
- **1-Click Rollback & Re-route ("Undo"):** Every remediation batch stores a pre-change snapshot inside tenant-isolated Atlassian Forge Storage. Revert items back to their original owner or re-route an entire batch to a different active manager in one click.
- **Enterprise Safety Guardrails:**
  - Server-side `ADMINISTER` permission verification on every scan, transfer, rollback, and settings change;
  - Configurable **Max Batch Size** cap (1–250 items per run);
  - **Protected Project Keys** exclusion list (locks sensitive projects like `SEC`, `FIN`, `LEGAL`);
  - Optional **Mandatory Audit Ticket / Reason** toggle for SOC 2 & ISO 27001 change control;
  - Automatic **Same-Owner No-Op Protection**.
- **Compliance Export (CSV & JSON):** Instant RFC-4180 CSV and structured JSON exports for SOC 2, ISO 27001, and internal IT audits.

## Security & Data Residency
- Built 100% natively on **Atlassian Forge** (`nodejs26.x`, UI Kit 2).
- **Zero external servers and zero external network egress** (`permissions.external` is not declared — eligible for the **Runs on Atlassian** trust badge).
- All Jira reads and writes execute via `asUser()` strictly under the logged-in Jira Administrator's real permissions.
