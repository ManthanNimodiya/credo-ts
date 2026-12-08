---
"@credo-ts/core": patch
---

CRL revocation checks now allow `validitySkewSeconds` of clock skew on `thisUpdate` and `nextUpdate`, so a CRL fetched right after it was published no longer fails as not yet valid. `X509CertificateRevocationList.verify` now requires a `skewSeconds` option.
