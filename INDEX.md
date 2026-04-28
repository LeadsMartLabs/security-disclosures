# Disclosure Index

Status legend: 🔒 = under embargo · ⏳ = vendor-notified, awaiting patch · 📢 = published with CVE.

## Pending advisories

| ID | Plugin | Title | Severity | Submitted | Tracking | Status |
|---|---|---|---|---|---|---|
| LMSRL-2026-001 | Rank Math SEO ≤ 1.0.268 | Unauthenticated Homepage SEO Metadata Overwrite via REST `updateMeta` (`objectID=0` permission bypass) | High (CVSS 7.3) | 2026-04-28 | Patchstack `501c6a39-7bbd-4096-9ae5-031040f706b1` | ⏳ vendor-validation |
| LMSRL-2026-002 | Rank Math SEO ≤ 1.0.268 | Authenticated SQL Injection at `LIMIT` clause via `/an/postsRowsByObjects` REST endpoint | High (CVSS 7.2) | — | — | 🔒 ready to submit |
| LMSRL-2026-003 | Breeze ≤ 2.4.5 (Cloudways) | Multisite Privilege Boundary Bypass via `is-network` POST flag | Critical (CVSS 9.6) | — | — | 🔒 ready to submit |
| LMSRL-2026-004 | Breeze ≤ 2.4.5 (Cloudways) | Missing File-Type Validation in `fetch_gravatar_from_remote` (arbitrary file write) | High (CVSS 7.6) | — | — | 🔒 ready to submit |

Additional findings from the same audits will be filed individually as separate advisories.

## Published advisories

_(populated as embargoes lift and CVEs are assigned)_

## Submission timeline

- **2026-04-28** — Lab launched. PGP key published. Patchstack mVDP submission #001 filed.
