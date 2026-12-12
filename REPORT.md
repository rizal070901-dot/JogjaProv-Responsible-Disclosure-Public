# Responsible Disclosure Report — JogjaProv

**Title:** Exposure of private-key-formatted material in a public JavaScript asset  
**Target:** https://www.jogjaprov.go.id/  
**Affected asset:** https://www.jogjaprov.go.id/assets/SectionStatistik-D_c4bF54.js  
**Evidence date:** 12 December 2026  
**Report type:** Responsible disclosure — credential material exposed in a public frontend asset

## 1. Executive summary

Passive inspection of a JavaScript asset available without authentication identified PEM-formatted private-key material together with code indicators consistent with JWT RS256 signing, Google's OAuth token endpoint, the analytics.readonly scope, and the Google Analytics Data API.

The asset was publicly retrievable and returned HTTP 200 OK with content type application/javascript and a content length of 14,938 bytes. Local static inspection identified PEM boundary markers and the integration indicators described above.

**Confirmed:** private-key-formatted material was present in a publicly served JavaScript asset.  
**Not established:** whether the key remains active, whether an OAuth token can be issued, the service account's effective IAM permissions, or whether Analytics data is accessible.

## 2. Affected asset and technical observations

- Host: www.jogjaprov.go.id
- Path: /assets/SectionStatistik-D_c4bF54.js
- HTTP status: 200 OK
- Content type: application/javascript
- Content length: 14,938 bytes
- Last-Modified observed: Fri, 27 Nov 2026 08:35:34 GMT
- SHA-256: 23b4765e8cc1bb2c9bffada37a3219b219693ad67c1f0c5038c8a6df0ee2c3af

Static indicators:
- PEM private-key begin/end markers.
- JWT RS256 signing logic.
- Google OAuth token endpoint reference.
- analytics.readonly scope.
- Google Analytics Data API reference.

Sensitive values and identifiers are deliberately omitted. No private key, access token, raw bundle, or raw archive is published here.

## 3. Observed code flow

1. A browser or unauthenticated HTTP client can retrieve the JavaScript asset from the public URL.
2. The server responds with HTTP 200 and JavaScript content.
3. Local static inspection identifies PEM-formatted private-key material.
4. The same asset contains indicators for JWT RS256 signing and Google's OAuth token endpoint.
5. The asset also contains indicators for the read-only Analytics scope and Google Analytics Data API.

This is a static-code observation only. The reporter did not request an OAuth token, use the credential, call the Analytics API with it, or access private data.

## 4. Potential security impact

If the exposed key is still active and its service account has relevant permissions, an unauthorized party obtaining the key could potentially impersonate that service account to request tokens and exercise its assigned permissions. Given the Analytics-related code indicators, the system owner should assess whether read access to an Analytics property is possible.

The actual impact cannot be established from the public artifact alone. This report does not claim successful token issuance, unauthorized Analytics access, or confirmed data exfiltration.

## 5. Safe reproduction

1. Perform an ordinary unauthenticated HTTP GET of the public asset.
2. Record the response status and relevant headers.
3. Calculate the SHA-256 digest of the downloaded sample.
4. Perform local static inspection for PEM boundary markers and integration indicators.
5. Do not copy, validate, use, or submit the exposed key to any external service.

No credential use or authenticated testing is required to reproduce the confirmed exposure.

## 6. Scope and testing limits

Testing was limited to a publicly accessible frontend asset and local static inspection. The reporter did not use the private key, request an OAuth token, call the Google Analytics Data API using the credential, access/export/modify private data, or perform brute force, exploitation, or internal-system testing.

The system owner should validate key status and effective permissions using its own administrative controls.

## 7. Recommended remediation

1. Revoke or disable the exposed key and rotate credentials.
2. Remove private-key material and JWT signing operations from frontend code.
3. Move Google API authentication to a trusted backend or an appropriate workload-identity mechanism.
4. Apply least privilege and restrict access to only required properties and operations.
5. Review Google Cloud Audit Logs, service-account activity, and Analytics activity for unrecognized use.
6. Purge CDN/browser caches and ensure old asset versions no longer serve sensitive material.
7. Add secret scanning to source control and CI/CD pipelines.

## 8. Request for coordinated handling

Please acknowledge receipt, validate the key status and service-account permissions internally, remediate the exposure, and review relevant logs as appropriate.

If the finding is validated and eligible under the applicable responsible-disclosure policy, the reporter respectfully requests consideration for a Letter of Recognition or certificate.

**Reporter:** Muchamad Shaiful Rizal  
**Contact:** rijalimen07@gmail.com

---

This public copy is intentionally sanitized. Detailed screenshots and supporting artifacts should be shared privately with the authorized security response team rather than published.
