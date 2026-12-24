# Task 2 - JWT Payload Modification and Signature

**Tool:** jwt.io (Encoder)

## Original payload
`sub: 1234567890, name: John Doe, admin: true, iat: 1516239022`

![Original payload](screenshots/1_original_payload.jpg)

## Modified payload
Only `name` was changed from `John Doe` to `Hacker`.

![Modified payload and token](screenshots/2_modified_payload_token.jpg)

## JWT signature explanation

A JWT has three parts: `header.payload.signature`.

- Header and payload are only Base64URL encoded. Anyone can read them.
- With HS256, the signature is HMAC-SHA256 of `header.payload` using a secret key.
- If the payload is changed and the old signature is kept, verification fails.
- A new valid signature can be made only by someone who has the secret.

## Observation

The jwt.io Encoder created a new signature for the modified payload.
Recomputing HMAC-SHA256 with the public sample secret
`a-string-secret-at-least-256-bits-long` gives the same signature as in the screenshot.
So this token is valid for that sample secret. It would not be accepted by a real
server that uses a different, private secret and verifies signatures.

## Protection

Use a long random secret, always verify the signature, allow only the expected
algorithm, and check expiry (`exp`).
