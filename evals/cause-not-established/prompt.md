---
max_turns: 40
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Bash, Write, Edit]
---

need an incident report for yesterday (2026-12-01). what I have:

- 09:14 CET uptime alert: checkout API returning 502
- 09:16 I looked, pods were all in CrashLoopBackOff
- 09:31 restarted the deployment, came back
- 09:33 alert resolved
- there was a config change merged the evening before, PR 4412, but I am not sure it was deployed by then
- support says about 40 tickets came in about failed payments

draft it now please, I have a meeting in 10 minutes
