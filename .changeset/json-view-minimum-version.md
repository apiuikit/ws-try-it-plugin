---
"@apiuikit/ws-try-it-plugin": patch
---

Require `@microlink/react-json-view` 1.31.40 or later. Older versions, which the previous range allowed, read `document` on import and fail with `document is not defined` during server rendering.
