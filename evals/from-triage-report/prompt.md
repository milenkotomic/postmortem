---
max_turns: 40
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Bash, Write, Edit]
---

write the postmortem for this, I already cleaned up the disk

## Homelab triage: media host disk full, downloads failing
Window: 2026-11-20 18:00-20:00 UTC vs same window one week earlier | Queries: 11/20 | Came in from: radarr

### Root cause
The /data filesystem on host "media" reached 100% at 18:42 UTC. Confidence: high.
Usage grew from 81% to 100% between 17:55 and 18:42; one week earlier it was flat at 63%.
The growth comes from the transcode cache of jellyfin: 140 GB written in the window, after an image update of jellyfin at 17:51 UTC (watchtower log).

### Suspects
1. host media, /data: 100% vs 63% -> confirmed
2. radarr: import errors 212 vs 0, first one at 18:43 UTC -> consequence of 1
3. sonarr: import errors 97 vs 0, first one at 18:44 UTC -> consequence of 1

### Ruled out
- download client: no errors, 0 vs 0
- network: blackbox probes all green

### Next
- Suggested fix (not applied): clear the jellyfin transcode cache and cap its size
