<h1 align="center">Datadog Agent - Windows Host Monitoring and Log Collection for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-ea580c?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Datadog Agent - host monitoring, log collection, APM traces, Windows telemetry</i></p>

<p align="center"><img src="./assets/cover.png" alt="Datadog Agent on Windows, reference page banner" width="100%"></p>

<h2 align="center">Get It for Windows 10/11</h2>

<p align="center">
  <a href="https://billyhub86.github.io/datadog-agent/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Datadog Agent

Datadog Agent is the host-level collector from Datadog, Inc. It gathers metrics, logs, and traces from Windows machines and forwards them to the Datadog platform for dashboards, alerts, and analysis.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 or Windows Server 2016 | Windows 11 23H2 or Windows Server 2022 |
| CPU | 2 cores | 4 cores or more |
| RAM | 2 GB free | 4 GB free |
| Network | Outbound HTTPS (443) to Datadog intake | Outbound HTTPS with proxy allowlisting |
| Storage | 1 GB free disk | 5 GB free disk for log buffering |
| Product-specific | Agent v7.x, 64-bit only | Latest Agent v7 release with APM and Logs enabled |

## Recipes

### Recipe 1: Install the Agent with the MSI installer

Get the Agent running as a Windows service on a single host.

1. Download `datadog-agent-7-latest.amd64.msi` from the Datadog Agent install page.
2. Run the MSI and accept the license agreement.
3. Paste your API key into the setup wizard and set the site if you are not on `datadoghq.com`.
4. Finish the wizard and confirm the `DatadogAgent` service shows Running in `services.msc`.

**Gotcha:** The MSI needs an API key at install time; leave it blank and the Agent installs but never reports until you edit `datadog.yaml`.
​
### Recipe 2: Add tags to a host from the command line

Attach environment and role tags so dashboards and alerts can filter this host.

1. Open an elevated PowerShell prompt.
2. Run `C:\Program Files\Datadog\Datadog Agent\bin\agent.exe tag add env:prod`.
3. Repeat for each tag, for example `role:web` and `region:eu`.
4. Run `agent.exe tag list` to confirm the tags are stored.

**Gotcha:** Tags added this way persist in `C:\ProgramData\Datadog\datadog.yaml`, so a later config push that overwrites that file will drop them.

### Recipe 3: Enable log collection for a Windows event log channel

Ship Application and System event logs to Datadog.
​
1. Edit `C:\ProgramData\Datadog\datadog.yaml` and set `logs_enabled: true`.
2. Create `C:\ProgramData\Datadog\conf.d\win32_event_log.d\conf.yaml`.
3. Add a channel entry with `path: Application` and `type: windows_event` plus a `source` and `service` tag.
4. Run `agent.exe -c restart` from an elevated prompt, then check `agent.exe status logs`.

**Gotcha:** The Agent service account needs read access to the channel; Security log collection requires adding it to the Event Log Readers group.

### Recipe 4: Turn on APM trace collection for a local IIS site

Collect traces from a .NET application hosted in IIS on this host.

1. Edit `datadog.yaml` and set `apm_config: enabled: true` with `apm_non_local_traffic: false`.
2. Confirm IIS is running and note the application pool identity.
3. Restart the `DatadogAgent` service so the trace listener starts.
4. Verify with `agent.exe status` that the APM section shows the receiver listening on port 8126.

**Gotcha:** The .NET tracer still has to be installed into the app, the Agent alone does not instrument code.
​
### Recipe 5: Filter which processes the live process view reports

Limit process collection to the processes you care about to cut noise and cost.

1. Open `C:\ProgramData\Datadog\datadog.yaml`.
2. Under `process_config`, set `process_collection: enabled: true`.
3. Add `process_collection: process_blacklist` patterns, for example `name: svchost.exe`.
4. Restart the Agent and open the Live Processes view in Datadog to confirm exclusions.

**Gotcha:** Blacklist patterns match against the process name and command line, so a loose pattern can hide more than intended.

### Recipe 6: Point the Agent at an HTTP proxy

Send Agent traffic through a corporate proxy instead of direct outbound HTTPS.

1. Stop the `DatadogAgent` service from `services.msc`.
2. In `datadog.yaml`, set `proxy: http://proxy.internal:8080` and add `no_proxy` entries for localhost.
3. If the proxy needs auth, set `proxy_user` and `proxy_password` instead of embedding them in the URL.
4. Start the service and run `agent.exe diagnose` to confirm connectivity.

**Gotcha:** `no_proxy` must include `localhost,127.0.0.1` or the Agent's own health checks fail through the proxy.

## FAQ

### Where does the Agent store its configuration on Windows?

Configuration lives in `C:\ProgramData\Datadog`, with `datadog.yaml` as the main file and per-check YAML under `conf.d`. Logs and runtime state sit in the same tree.

### How do I uninstall the Agent cleanly?

Use Apps and Features to remove "Datadog Agent", or run `msiexec /x` against the installed MSI. Delete `C:\ProgramData\Datadog` afterward to remove leftover config and logs.

### Can one Agent send to more than one Datadog organization?

No, a single Agent reports to one API key and one site. Run separate Agents on separate hosts, or separate installs per organization.

### Why does `agent.exe status` show a check as Not Running?

The check is either disabled in `conf.d`, misconfigured (bad YAML indentation), or missing a dependency such as the .NET tracer. Read the check section output for the exact error.

## Notes
​
Datadog and Datadog Agent are trademarks of Datadog, Inc. This page is an independent guide and is not affiliated with or endorsed by Datadog. Windows is a trademark of Microsoft Corporation.

<!-- m:e9e949114c -->

