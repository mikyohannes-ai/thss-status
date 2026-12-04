# Ground Motion Scaling: release status

`gms-killswitch.json` controls whether the Ground Motion Scaling desktop app (Tonkin + Taylor, New Zealand only) may be used.
The app reads it at start-up and every 4 hours from
https://raw.githubusercontent.com/mikyohannes-ai/thss-status/main/gms-killswitch.json

| Field | Effect |
|---|---|
| `enabled` | `false` stops every copy of the app; `message` says why |
| `minVersion` | copies older than this stop and are asked to update |
| `message` | shown on the app's start screen |
| `latestVersion`, `downloadUrl` | tell users a newer build exists and where to get it |

This repository is public so the app can read the file without a password. **Never put confidential information in it.**
Only the owner changes it. Edit the file on GitHub; it takes effect within about 5 minutes. The commit history records every change.
