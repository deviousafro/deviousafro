# Hey, I'm Danny 👋

Systems Engineer working across on-prem SharePoint, SQL Server, and Windows Server infrastructure — with a growing interest in self-hosting, automation, and building tools that make infrastructure work easier to reason about.

## What I work with

**Professionally:**
- SharePoint Server administration (multi-tier, multi-farm environments)
- SQL Server Always On Availability Groups
- PowerShell automation & tooling — scheduled monitoring scripts, farm health checks, self-service diagnostic tools
- Azure DevOps pipelines
- F5 BIG-IP administration
- Windows Server infrastructure (currently mid-cycle on a Server 2025 / SQL 2025 upgrade rollout)

**In the home lab:**
- Self-hosted AI server running Ollama + Open WebUI behind Caddy and Tailscale
- Jellyfin media server (recently migrated a full library from Windows to Ubuntu — [wrote up the process here](https://github.com/deviousafro/jellyfin-migration-runbook) in case it saves someone else a headache)
- Home Assistant + MQTT + assorted smart home integrations
- ESP32 / microcontroller projects, solar charging, Meshtastic mesh radio

## A few repos to check out

- 🩺 [`SQL-Availability-Group-Sync-Monitor`](https://github.com/deviousafro/SQL-Availability-Group-Sync-Monitor) — monitors AG sync health
- 🔁 [`Check-AG-Primary-Replica-Auto-Failback`](https://github.com/deviousafro/Check-AG-Primary-Replica-Auto-Failback) — auto-fails SQL Availability Groups back to their preferred node after a reboot, with HTML email reporting
- 🏥 [`test-sp-farm-health`](https://github.com/deviousafro/test-sp-farm-health) — 11-point SharePoint farm health check (servers, databases, search, AG replicas, ULS errors, and more)
- 🧭 [`Cluster-Resource-Owner`](https://github.com/deviousafro/Cluster-Resource-Owner) — checks and corrects Windows Failover Cluster resource ownership drift
- 📄 [`Backup-ULS-Logs-for-SharePoint-Servers`](https://github.com/deviousafro/Backup-ULS-Logs-for-SharePoint-Servers) — backs up ULS logs from a SharePoint on-prem farm
- 🎬 [`jellyfin-migration-runbook`](https://github.com/deviousafro/jellyfin-migration-runbook) — step-by-step guide for migrating a Jellyfin library from Windows to Ubuntu, including the gotchas that'll actually trip you up

## Currently building / tinkering with

- 🔧 A PSRemoting-based desktop toolkit for AG failover and SharePoint farm health checks
- 🖨️ 3D printing projects
- ⛵ Learning to sail
- 📈 Keeping an eye on the EV sector

## Find me

Always happy to talk infrastructure, automation, or home lab builds.

---
*This profile is a work in progress — more repos and writeups coming as I clean them up for sharing.*
