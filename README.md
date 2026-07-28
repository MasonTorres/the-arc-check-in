# The Azure Arc Check-In

A monthly, chaptered deep-dive video series on **Azure Arc for servers** — practical, screen-capture walkthroughs for server and infrastructure admins.

**Hub:** [aka.ms/the-arc-check-in](https://aka.ms/the-arc-check-in)

**Schedule source of truth:** [The-Arc-Checkin-Schedule (SharePoint)](https://microsoft.sharepoint.com/teams/AzureArcPlatform/Lists/TheArcCheckinSchedule/AllItems.aspx)

| #   | Target     | Track      | Episode                                                                                                            | Learn docs                                                                                            | YouTube | Blog  |
| --- | ---------- | ---------- | ------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- | ------- | ----- |
| 1   | 2026-06    | Onboarding | [Onboarding Azure Arc at Scale](#episode-1--onboarding-azure-arc-at-scale)                                         | [Learn](https://learn.microsoft.com/azure/azure-arc/servers/onboard-service-principal)                | _TBD_   | _TBD_ |
| 2   | 2026-08-06 | Security   | [**Windows Server 2016 ESU through Azure Arc**](#episode-2--windows-server-2016-esu-through-azure-arc) — _next up_ | [Learn](https://learn.microsoft.com/azure/azure-arc/servers/deliver-extended-security-updates)        | _TBD_   | _TBD_ |
| 3   | 2026-08-03 | Onboarding | Onboarding Arc — Service Attach Wizard                                                                             | [Learn](https://learn.microsoft.com/azure/azure-arc/servers/onboard-portal)                           | _TBD_   | _TBD_ |
| 4   | 2026-08-20 | Updates    | Enabling Azure Update Manager (AUM)                                                                                | [Learn](https://learn.microsoft.com/azure/update-manager/overview)                                    | _TBD_   | _TBD_ |
| 5   | 2026-08-27 | Updates    | Hotpatch is now free on Arc-enabled Windows Server 2025                                                            | [Learn](https://learn.microsoft.com/windows-server/get-started/hotpatch)                              | _TBD_   | _TBD_ |
| 6   | 2026-09-24 | Management | Create & remediate Azure Policy on Arc                                                                             | [Learn](https://learn.microsoft.com/azure/governance/policy/how-to/remediate-resources)               | _TBD_   | _TBD_ |
| 7   | 2026-09    | Management | Machine Configuration (DSC v3) on Arc                                                                              | [Learn](https://learn.microsoft.com/azure/governance/machine-configuration/overview)                  | _TBD_   | _TBD_ |
| 8   | 2026-10    | Management | Inventory + Change Tracking that's actually useful                                                                 | [Learn](https://learn.microsoft.com/azure/automation/change-tracking/overview-monitoring-agent)       | _TBD_   | _TBD_ |
| 9   | 2026-10    | Security   | User-Assigned Managed Identity (UAMI) for Arc-enabled servers                                                      | [Learn](https://learn.microsoft.com/azure/azure-arc/servers/managed-identity-authentication)          | _TBD_   | _TBD_ |
| 10  | 2026-11    | Management | SSH & RDP                                                                                                          | [Learn](https://learn.microsoft.com/azure/azure-arc/servers/ssh-arc-overview)                         | _TBD_   | _TBD_ |
| 11  | 2026-11    | Updates    | Arc-Connected Microsoft Connected Cache (MCC)                                                                      | [Learn](https://learn.microsoft.com/windows/deployment/do/waas-microsoft-connected-cache)             | _TBD_   | _TBD_ |
| 12  | 2026-12    | Management | Arc-Connected Configuration Manager                                                                                | [Learn](https://learn.microsoft.com/mem/configmgr/core/get-started/2024/technical-preview-2401)       | _TBD_   | _TBD_ |
| 13  | 2026-12    | Updates    | Hybrid patching story end-to-end                                                                                   | [Learn](https://learn.microsoft.com/azure/update-manager/manage-arc-enabled-servers-programmatically) | _TBD_   | _TBD_ |

### Idea backlog (not yet scheduled)

| Track      | Topic                                                     | Notes                                                                            |
| ---------- | --------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Security   | Arc-enabled server security overview — Deploying Defender | —                                                                                |
| Security   | Configuration management (CIS) and compliance             | —                                                                                |
| Security   | Locking down the Arc agent                                | Least-privilege agent settings                                                   |
| Updates    | Update Management — future of WSUS                        | —                                                                                |
| Management | SSH & RDP — RDP over SSH                                  | Follow-up to the SSH & RDP episode                                               |
| Management | Azure Arc governance & cost optimization                  | ARG queries surfacing licensed-vs-enabled gaps (Defender, ESU, AUM, AMA)         |
| Management | Azure File Sync extension                                 | [Learn](https://learn.microsoft.com/azure/storage/file-sync/file-sync-extension) |
| —          | EMM general availability                                  | Target 2026-10                                                                   |
| —          | Advisor recommendations and alerts                        | —                                                                                |

---

## Episode details

> Detailed write-ups are added here once an episode's video is published and its YouTube link is live.

### Episode 1 — Onboarding Azure Arc at Scale

**Month:** 2026-06 · **Track:** Onboarding · **Runtime:** ~5 min · **YouTube:** _TBD_

Onboard a thousand-plus Windows and Linux servers, spread across multiple
datacenters, into Azure Arc in one pass — using a service principal and a single
generated onboarding script. This deep dive walks the actual setup and
configuration for both deployment paths — **Ansible** and **Group Policy (GPO)** —
then the three pitfalls (proxy, TLS interception, duplicate machine names) that
cause most failed registrations, and the one command that catches them before you
go wide.

**In this episode**

- **Generate one onboarding script** from the Azure portal (subscription, resource group, region, tags) using a **service principal** scoped to only the _Azure Connected Machine Onboarding_ role — the identity path that scales to a fleet.
- **Path 1 — Ansible:** inventory (SSH for Linux, WinRM for Windows), vaulted secrets, and a short playbook that pushes and runs the onboarding script. Best for Linux-heavy / playbook-driven estates.
- **Path 2 — Group Policy (GPO):** a remote share hosting the agent + script, a generated GPO, and OU-scoped security filtering. Best for AD-joined Windows servers.
- **Validate:** watch both cohorts land in the Arc blade with tags already attached, and confirm the rollout with an Azure Resource Graph query.

**Relevant links**

- [Connect machines at scale using a service principal](https://learn.microsoft.com/azure/azure-arc/servers/onboard-service-principal)
- [Connect machines at scale with Ansible playbooks](https://learn.microsoft.com/en-us/azure/azure-arc/servers/onboard-ansible-playbooks)
- [Connect machines at scale using Group Policy with a PowerShell script](https://learn.microsoft.com/en-us/azure/azure-arc/servers/onboard-group-policy-powershell)
- [`azcmagent check` — network connectivity validation](https://learn.microsoft.com/azure/azure-arc/servers/azcmagent-check)
- [Azure Arc network requirements (endpoints to allow-list)](https://learn.microsoft.com/azure/azure-arc/servers/network-requirements)
- [Transcript / video script (SharePoint)](https://microsoft.sharepoint.com/:w:/t/AzureArcPlatform/cQr5oVS42N6kQ5PzXON-0LqWEgUCvrmtfRmZd2ijiJP42fdeZw)

### Episode 2 — Windows Server 2016 ESU through Azure Arc

**Target:** 2026-08-06 · **Track:** Security · **Runtime:** ~2:30 · **YouTube:** _TBD_

Windows Server 2016 reaches end of support on **January 12, 2027**. This short
episode shows how **Extended Security Updates (ESU) enabled by Azure Arc** give
customers a streamlined, **keyless** path to keep eligible servers protected while
they migrate, modernize, or decommission older infrastructure — no volume-licensing
keys, no per-server activation, no annual-only purchase cycle.

**In this episode**

- **Connect first:** onboard Windows Server 2016 machines to Azure Arc by installing the Azure Connected Machine agent — one inventory for servers across on-premises, edge, and multicloud.
- **Create the ESU license in Azure:** subscription and resource group, license name, Software Assurance confirmation, edition, and core count — created from the Extended Security Updates experience in the portal.
- **Link coverage to machines:** select the eligible Arc-enabled WS2016 servers, pick the license you just created, and enable ESU.
- **Keep your existing patching tools:** once enrolled, updates flow through whatever you already use — Windows Update, WSUS, Configuration Manager, or Azure Update Manager.
- **Why the model matters:** centralized coverage visibility, keyless activation, and Azure-based billing you can adjust as servers are upgraded, migrated, or retired — instead of treating the estate as static for a full year.
- **ESU is a bridge, not the destination:** the goal is still to upgrade or modernize; ESU buys time to finish that work safely.

**Chapters**

| Time | Chapter                                          |
| ---- | ------------------------------------------------ |
| 0:00 | Intro — Windows Server 2016 end of support       |
| 0:15 | Why Azure Arc for ESU                            |
| 0:45 | The three-step customer flow                     |
| 1:10 | Portal walkthrough — create and link ESU license |
| 1:55 | Why this model matters                           |
| 2:20 | Recap + next steps                               |

**Relevant links**

- [Deliver Extended Security Updates for Windows Server 2016 with Azure Arc](https://learn.microsoft.com/azure/azure-arc/servers/deliver-extended-security-updates)
- [Prepare to deliver Extended Security Updates](https://learn.microsoft.com/azure/azure-arc/servers/prepare-extended-security-updates)
- [Connect machines to Azure Arc (Connected Machine agent)](https://learn.microsoft.com/azure/azure-arc/servers/deployment-options)
- [Windows Server 2016 end of support](https://learn.microsoft.com/lifecycle/products/windows-server-2016)
- [Azure Update Manager overview](https://learn.microsoft.com/azure/update-manager/overview)
- [Transcript / video script (SharePoint)](https://microsoft.sharepoint.com/:w:/t/AzureArcPlatform/cQpGQuwS2i1nSbJY9kw61UkmEgUC9ROaV8yzGbuZBJONl2rOpA)
