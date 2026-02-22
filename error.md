# Error Codes

The OPDS family of specifications uses the [Problem Details JSON Object](https://datatracker.ietf.org/doc/html/rfc9457#name-the-problem-details-json-ob) from [RFC 9457](https://datatracker.ietf.org/doc/html/rfc9457) for error handling.

This document defines a list of well-known values for `type` and `title` tied to HTTP status codes.

## OPDS Progression

| HTTP Status Code | Type | Title |
| ---------------- | ---- | ----- |
| `400 Bad Request` | <span id="progression-invalid-payload">`https://registry.opds.io/error#progression-invalid-payload`</span> | Progression could not be updated due to an invalid payload. |
| `403 Forbidden` | <span id="progression-incorrect-user">`https://registry.opds.io/error#progression-incorrect-user`</span> | Progression could not be updated for the current user. |
| `403 Forbidden` | <span id="progression-locked">`https://registry.opds.io/error#progression-locked`</span> | Progression can no longer be updated for this publication. |
| `409 Conflict` | <span id="progression-date">`https://registry.opds.io/error#progression-date`</span> | A more recent progression point is already available. |