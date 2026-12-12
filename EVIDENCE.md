# Technical Evidence Summary

This index records the observations supporting the public disclosure report. It does not contain the credential or raw JavaScript asset.

| Evidence item | Observation | Limitation |
|---|---|---|
| Public asset retrieval | The target JavaScript asset was retrievable without authentication and returned HTTP 200. | Proves public delivery only. |
| Response metadata | Content-Type was application/javascript; Content-Length was 14938. | Does not establish whether embedded credentials are active. |
| Static PEM markers | PEM begin/end markers were identified in the locally inspected sample. | Does not prove key validity or usability. |
| JWT/OAuth indicators | Code indicators for JWT RS256 and Google's OAuth token endpoint were present. | No token request was made. |
| Analytics indicators | The analytics.readonly scope and Google Analytics Data API references were present. | No API request or data access was performed. |
| SHA-256 | 23b4765e8cc1bb2c9bffada37a3219b219693ad67c1f0c5038c8a6df0ee2c3af | Identifies the inspected sample; it is not proof of credential validity. |

## Handling of supporting evidence

Screenshots and detailed response captures are retained separately for private submission to the authorized security team. This public repository intentionally does not include raw bundles, keys, tokens, archives, service-account identifiers, or unredacted screenshots.

## Validation still required by the system owner

- Confirm whether the exposed key is active or has already been revoked.
- Determine the service account's effective IAM roles and resource-level access.
- Review Cloud Audit Logs and Analytics activity for anomalous use.
- Confirm credential rotation and removal from all frontend build artifacts and caches.

## Published sanitized screenshots

- [E01 — Public JavaScript Asset](evidence/E01_Public_JavaScript_Asset.png)
- [E02 — Google OAuth Flow](evidence/E02_Google_OAuth_Flow.png)
- [E03 — SHA-256 Verification](evidence/E03_SHA256_Verification.png)
- [E06 — HTTP Headers](evidence/E06_HTTP_Headers.txt)
- [E07 — SHA-256 Text](evidence/E07_SHA256_Verification.txt)
- [E08 — Redacted Static Indicators](evidence/E08_Redacted_Indicators.txt)

- [E04 — Evidence Manifest](evidence/E04_Evidence_Manifest.md)
- [E05 — Safe Reproduction](evidence/E05_Safe_Reproduction.md)
