## 0.9.1

Type-check the classes that call google-cloud-bigquery at compile time, so an upgrade that removes or renames a method there
fails the build instead of failing at runtime. No runtime change.

## 0.9.0

Use micronaut-security-utils 4.1.0: a request whose token arrives while a cold instance is still loading the published
key set waits for it instead of being rejected with 401. Start from a JDK AOT cache trained at deploy time and compile
with C1 only, so a cold instance is ready in about half the time without a burst of compilation memory.

## 0.8.0

Upgrade to Micronaut platform 5.2.11 and Gradle 9.9.4, and run controllers on virtual threads
(`thread-selection: AUTO`), so a slow downstream call no longer holds up other requests on the instance. Libraries
aligned with the platform: micronaut-security-utils 4.0.1. Upgraded google-cloud-bigquery 2.80.0 and gson 2.15.0.
reactor-core now follows the platform's version.

## 0.7.0

Trust only auth's published key set for access tokens (micronaut-security-utils 4.0.0): tokens signed with the former
shared HS512 key are refused, and the key set loads at startup and refreshes in the background, so requests never fetch
keys themselves.

## 0.6.0

Verify access tokens with the shared `TokenVerifier` (micronaut-security-utils 3.4.1): RS256 tokens signed by a key in
auth's published key set are accepted alongside legacy HS512 tokens, which still need `signingKey`.

Upgrade secure-http-utils to 3.3.0 and gradle-acceptance-plugin to 3.0.2.

## 0.5.0

Add security to create object endpoint. Update dependencies.

## 0.4.0

Upgrade to micronaut 5, java 25. Update dependencies.

## 0.3.0

Add delete. Update with test and deploy events. Add acceptance tests.

## 0.2.0

Fix bug with read and read all, add unit tests

## 0.1.0

Initial release with create, list and read implemented