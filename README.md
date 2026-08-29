# API Testing - Postman

Postman collection testing the reqres.in REST API.

10 requests, 21 assertions, covering GET, POST, PUT and DELETE.

## Running it

1. Install Postman
2. Import > select `Reqres_API_Tests.json`
3. Open a request and hit Send, or use Run collection to run all 10

## What's covered

- GET single user, user list with pagination, and a 404 for a missing user
- POST creating a user (201) and logging in (token returned)
- PUT updating a user
- DELETE returning 204
- Negative tests: login without a password (400), register without a password
  (400), and a request with no API key (401)

Assertions check status codes, response fields, and response time under 2
seconds.

## Result

Ran the full collection: 20 of 21 assertions passed.

The one failure was TC10, which expects a GET request with no API key to be
rejected with 401. It actually came back 200. So the API key does not seem to
be enforced on GET endpoints on reqres.in, only on writes. Left the test as is
rather than changing it to pass, since the point was to check the assumption
and the assumption turned out to be wrong.

## Note on the API key

reqres.in needs `x-api-key: reqres-free-v1` on every request. That's their own
public test key, not a secret.
