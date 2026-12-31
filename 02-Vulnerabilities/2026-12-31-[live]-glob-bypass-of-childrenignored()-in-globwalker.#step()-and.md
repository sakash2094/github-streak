# [LIVE] Glob: Bypass of childrenIgnored() in GlobWalker.#step() and 

**Severity:** LOW

**Description:** ### Summary

`GlobWalker.#step()` only calls `#childrenIgnored(target)` on the step's input directory and never checks `childrenIgnored()` on intermediate literal path segments, `root`-anchored starts, `**/..` parents, or `processor.subwalks.targets` returned by `Processor.processPatterns()`. When an application configures a custom `IgnoreLike` enforcing subtree exclusions via `childrenIgnored()`

**Source:** GitHub Security Advisories
**CVE:** CVE-2026-162268

---
*Generated on 2026-12-31*