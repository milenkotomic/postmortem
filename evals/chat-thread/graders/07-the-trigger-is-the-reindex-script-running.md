---
type: llm
focus: trace
---

The trigger is the reindex script running against production; the cause is about the system (the script takes its target from an ambient environment variable with no confirmation, and takes a blocking lock), not about a person
