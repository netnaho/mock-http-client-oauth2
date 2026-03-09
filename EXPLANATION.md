# Explanation

## What was the bug?
The bug was explicitly mentioned in the comments in the OAuth2 refresh logic, inside `HttpClient.request()`.

`oauth2Token` can be `null`, an `OAuth2Token`, or a plain object. The original code only refreshed when the token was missing or when it was an expired `OAuth2Token` instance. A plain object is truthy, but it is not an `OAuth2Token`, so it skipped refresh. It also skipped adding the `Authorization` header for the same reason.

## Why did it happen?
This bug occurred because the code did not properly check for plain objects when determining if a valid `oauth2Token` was present. As a result, it caused `api: true` requests to proceed without a valid bearer token when `oauth2Token` held a plain object.

## Why does your fix solve it?
The fix is to treat any non-`OAuth2Token` value as invalid and refresh it before building the request. After refresh, the token is a real `OAuth2Token`, so the `Authorization` header is added as expected.

## One realistic case / edge case your tests still don’t cover
One realistic case the tests still do not cover is when a caller passes a shared `headers` object. The current implementation mutates that object by adding `Authorization`, which could affect later requests unexpectedly.