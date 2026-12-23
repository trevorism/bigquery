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