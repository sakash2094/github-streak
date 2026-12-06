# [LIVE] Istio: Workload identity impersonation via a mis-encoded SAN

**Severity:** HIGH

**Description:** ### Summary

A URI SAN is a context-specific, primitive GeneralName with tag number 6 (identifier octet `0x86`). `ExtractIDsFromSAN` ([san.go](https://github.com/istio/istio/blob/1.32.0/security/pkg/pki/util/san.go#L149-L194)) matched on the tag number alone, ignoring the ASN.1 class and the constructed bit, and an unmapped tag fell through to a DNS identity. So an entry in another class with tag

**Source:** GitHub Security Advisories
**CVE:** CVE-2026-145366

---
*Generated on 2026-12-06*