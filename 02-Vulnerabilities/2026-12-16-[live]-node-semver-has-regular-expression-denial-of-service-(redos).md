# [LIVE] node-semver has Regular Expression Denial of Service (ReDoS)

**Severity:** MEDIUM

**Description:** ### Summary

Parsing a crafted version range containing a long sequence of `v` or `=` characters can cause excessive CPU use in `semver`. Processing time grows quadratically with input length: doubling the input length takes approximately four times as long to process.

### Impact

The impact is denial of service only. Range parsing is synchronous, so a slow parse can block the Node.js event loop

**Source:** GitHub Security Advisories
**CVE:** CVE-2026-137201

---
*Generated on 2026-12-16*