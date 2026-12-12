# [LIVE] convex: DNS rebinding can execute code on a developer’s comp

**Severity:** HIGH

**Description:** ## Summary
**Fix: update to `convex@1.48.0` or later and restart `npx convex dev`.**

In `convex` 1.41.0 to 1.47.0, the local dashboard that `npx convex dev` serves in anonymous mode (including [agent mode](https://docs.convex.dev/cli/agent-mode)) was vulnerable to DNS rebinding. A malicious website could read the deployment's admin key from the dashboard server, then deploy code to the local depl

**Source:** GitHub Security Advisories
**CVE:** None

---
*Generated on 2026-12-12*