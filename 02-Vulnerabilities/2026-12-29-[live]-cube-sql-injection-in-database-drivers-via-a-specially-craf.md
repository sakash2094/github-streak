# [LIVE] Cube: SQL Injection in database drivers via a specially craf

**Severity:** HIGH

**Description:** ### Impact

A specially crafted request may allow an authenticated user to perform SQL injection in Cube deployments using an affected database driver. Depending on the data source and configuration, this may bypass row-level security and disclose data the user is not authorized to access, including data belonging to other tenants. The reported impact is unauthorized data disclosure; data modifica

**Source:** GitHub Security Advisories
**CVE:** CVE-2026-161194

---
*Generated on 2026-12-29*