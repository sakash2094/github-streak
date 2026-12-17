# [LIVE] vllm explicit truncation-side handling can cause excessive t

**Severity:** MEDIUM

**Description:** ## Summary

An explicit prompt truncation side can cause the vLLM frontend to tokenize more text than the configured context requires.

## Details

The frontend performed truncation after tokenization when a request selected a truncation side explicitly. That path skipped an earlier text-length check, leaving the amount of tokenizer work dependent on the full prompt text.

## Impact

Excessive tok

**Source:** GitHub Security Advisories
**CVE:** CVE-2026-59718

---
*Generated on 2026-12-17*