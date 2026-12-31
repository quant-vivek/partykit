---
"partyserver": patch
---

Fix a connection being dropped from `getConnection()`, `getConnections()` and `broadcast()` on non-hibernating servers when an older connection with the same id closed after it.
