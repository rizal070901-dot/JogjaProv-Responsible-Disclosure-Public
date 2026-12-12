# Safe Reproduction and Validation Notes

## Purpose

Enable the receiving security team to reproduce the reported observation without exercising the exposed credential.

## Reproduction (public, read-only)

1. Open the public website: https://www.jogjaprov.go.id/
2. In browser Developer Tools, inspect JavaScript resources loaded by the page.
3. Locate the public asset: `/assets/SectionStatistik-D_c4bF54.js`.
4. Open the asset as text or download it for local inspection only.
5. Search locally for non-secret indicators:
   - PEM boundary strings `BEGIN PRIVATE KEY` and `END PRIVATE KEY` (do not display or copy the content between them);
   - `RS256` or `RSASSA-PKCS1-v1_5`;
   - Google's OAuth token endpoint;
   - `analytics.readonly`;
   - Google Analytics Data API endpoint.
6. Stop after confirming static indicators. Do not parse, load, test, or use the private key.

## Observations reported

- The asset was served publicly with HTTP 200.
- Static inspection identified PEM-formatted private-key material and code indicators consistent with JWT signing and Google's OAuth token endpoint.
- The code references the Analytics read-only scope and Google Analytics Data API.

## What is not established

- Whether the private key is still enabled or has already been revoked.
- Whether the corresponding service account can currently mint tokens.
- Which IAM roles or Analytics permissions are effective.
- Whether any unauthorized party has used the credential or accessed data.
- Whether the Analytics property contains confidential or personal information.

## Owner-side verification requested

The authorized system owner/CSIRT can verify these points without asking the reporter to use the exposed credential:

1. Identify the affected key through internal administrative records and revoke/rotate it if still active.
2. Review service-account key inventory and IAM bindings.
3. Review Cloud Audit Logs for key use, token issuance, and relevant API activity.
4. Review Google Analytics access or administrative audit records where available.
5. Confirm that the frontend bundle and CDN/cache copies have been purged.
6. Confirm that the replacement design keeps credentials on a trusted server or uses workload identity.

## Impact statement

The confirmed issue is exposure of private-key-formatted material in a publicly accessible JavaScript asset. If the key remains active and the associated service account has effective permissions, a party possessing the key may be able to authenticate as that service account and exercise those permissions. This is a conditional risk; successful authentication or data access was not tested or claimed.

## Evidence handling and scope

Do not include the raw bundle, private-key body, token, credential JSON, or unredacted terminal output in the submission. Screenshots must show only sanitized code context and metadata. The reporter's activity was limited to unauthenticated public HTTP retrieval and local static inspection; no credentials were used, no APIs were called with the exposed key, no private data was accessed, and no target state was changed.
