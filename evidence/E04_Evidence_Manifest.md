# Evidence Manifest — JogjaProv Responsible Disclosure

**Target:** https://www.jogjaprov.go.id/  
**Observed asset:** https://www.jogjaprov.go.id/assets/SectionStatistik-D_c4bF54.js  
**Observation date:** 2026-12-12  
**Handling:** Sanitized evidence only. Do not attach or publish the raw JavaScript bundle or any credential material.

## Finding

A publicly served JavaScript asset was observed to contain PEM-formatted private-key material and client-side code indicators associated with JWT RS256 signing, Google's OAuth token endpoint, the Analytics read-only scope, and Google Analytics Data API.

**Confirmed:** static exposure of private-key-formatted material in a public frontend asset.  
**Not confirmed:** whether the key is currently active, whether OAuth token issuance succeeds, the service account's effective IAM permissions, or whether Analytics data can be accessed.

## Evidence index

| ID | File | What it supports | Limitation |
|---|---|---|---|
| E01 | E01_Public_JavaScript_Asset.png | Public JavaScript asset shown in browser developer tools | Supports public asset delivery; no secret value should be visible |
| E02 | E02_Google_OAuth_Flow.png | Sanitized code context showing JWT/OAuth/Analytics indicators | Static code context only |
| E03 | E03_SHA256_Verification.png | Recorded SHA-256 verification output | Identifies the inspected sample |
| E04 | This manifest | Evidence inventory and limitations | Not independent proof |
| E05 | Safe_Reproduction_and_Validation.md | Safe, read-only reproduction steps | No credential use |
| E06 | E06_HTTP_Headers.txt | HTTP response headers | Proves delivery metadata only |
| E07 | E07_SHA256_Verification.txt | Text record of asset hash | Does not prove credential validity |
| E08 | E08_Redacted_Indicators.txt | Boolean static indicator results | Does not prove key activity or data access |

## Asset integrity metadata

- HTTP status: 200 OK (recorded during observation)
- Content type: application/javascript
- Content length: 14,938 bytes
- SHA-256: `23b4765e8cc1bb2c9bffada37a3219b219693ad67c1f0c5038c8a6df0ee2c3af`

Sensitive identifiers and credential values are omitted from this submission copy.

## Evidence limitations

The raw bundle and key material are intentionally excluded. The screenshot set and static indicators support the observation of public asset delivery and code indicators, not that the exposed key remains valid or that protected data was accessed. The recorded SHA-1 values identify screenshot files as recorded; they are not substitutes for the asset SHA-256.

## Scope-safe validation requested from the owner

1. Confirm whether the exposed key is active or has already been revoked.
2. Review service-account key inventory and effective IAM bindings.
3. Review Cloud Audit Logs for key use, token issuance, and relevant API activity.
4. Review Analytics administrative/audit records where available.
5. Confirm that the frontend bundle and CDN/cache copies have been purged.
6. Confirm that credentials are held only on a trusted server or replaced with workload identity.

## Safety and scope

The reporter performed only public HTTP retrieval and local static inspection. No key was used, no OAuth token was requested, no Analytics API was called with the credential, no private data was accessed, and no target state was changed. Owner-side validation is reserved for the authorized system owner/CSIRT.
