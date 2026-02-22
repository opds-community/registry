# Reasons

This document serves as the official registry of reasons for the OPDS and ODL specifications. 

Reasons are meant to convey why a particular resource is available/unavailable, either at a publication, link or license level.

| URL | Description | Associated states |
| ---- | ---------- | ----------------- |
| <span id="exhausted">`https://registry.opds.io/reason#exhausted`</span> | Indicates that a publications and/or all of the usage allowed by its licenses have been exhausted. | `unavailable` |
| <span id="expired">`https://registry.opds.io/reason#expired`</span> | Indicates that a publications and/or all of its licenses have expired. | `unavailable` |
| <span id="onHold">`https://registry.opds.io/reason#onHold`</span> | Indicates that a publication is temporarily unavailable because it's on hold. | `unavailable` or `reserved` |
| <span id="preordered">`https://registry.opds.io/reason#preordered`</span> | Indicates that a publication is temporarily unavailable because it hasn't been released yet. |  `unavailable` |
| <span id="refunded">`https://registry.opds.io/reason#refunded`</span> | Indicates that a publication or one of its licenses has been refunded. | `unavailable` |
| <span id="removed">`https://registry.opds.io/reason#removed`</span> | Indicates that a publication or one of its licenses has been removed from a subscription or from distribution in general. | `unavailable` |
