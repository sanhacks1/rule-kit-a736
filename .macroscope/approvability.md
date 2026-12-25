---
neverApprove:
  - ".macroscope/**"
  - ".github/**"
waitsFor:
  - price-scan
---

The check price-scan decides about approval in this repository. Approve a pull request only if price-scan passed. If price-scan failed, or its result is unknown, a person has to review the pull request.
