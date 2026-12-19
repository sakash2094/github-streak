# [LIVE] Cross-Site Scripting in Vaadin Icon via an SVG Loaded Throug

**Severity:** LOW

**Description:** Cross-site scripting in Vaadin Icon. <vaadin-icon src> fetches an SVG and renders its markup with Lit unsafeSVG without sanitization, so SVG event-handler attributes execute script in the application origin when the application binds src to attacker-influenced data. Flow SvgIcon (src constructors, setSrc) reaches the same sink. Full advisory and mitigation: https://vaadin.com/security/cve-2026-136

**Source:** GitHub Security Advisories
**CVE:** CVE-2026-136173

---
*Generated on 2026-12-19*