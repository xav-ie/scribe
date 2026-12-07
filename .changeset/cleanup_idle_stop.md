---
default: minor
---

# Start the cleanup model on demand

`services.scribe.cleanup.server.idleStop` (for example `"15min"`) has systemd hold the cleanup port, start llama-server on the first request and stop it after that long without one, so the model holds no RAM or GPU memory between meetings. A cold start adds a few seconds to the first cleanup.
