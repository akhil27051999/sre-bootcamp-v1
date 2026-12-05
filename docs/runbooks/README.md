# Runbooks

One file per alert, named exactly after the alert: `<AlertName>.md`, created from [../templates/runbook.md](../templates/runbook.md).
Each alert rule must set `annotations.runbook_url` to its file.

Alerts currently defined in `helm/prometheus/values.yaml`:

| Alert | Runbook | `runbook_url` set? | Keep / tune / delete? |
|---|---|---|---|
| HighCPUUsage | ⬜ | ⬜ | |
| HighDiskUsage | ⬜ | ⬜ | |
| HighRequestRate | ⬜ | ⬜ | |
| ErrorRateSpike | ⬜ | ⬜ | |
| HighP99Latency | ⬜ | ⬜ | |
| VaultPodRestarted | ⬜ | ⬜ | |
| ArgoCDServerRestarted | ⬜ | ⬜ | |
| PostgresPodRestarted | ⬜ | ⬜ | |
| EndpointDown | ⬜ | ⬜ | |
| HighEndpointLatency | ⬜ | ⬜ | |

Before writing each runbook, fill in the last column: if you can't name the user impact, should this alert page anyone?
