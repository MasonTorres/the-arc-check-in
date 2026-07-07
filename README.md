# The Azure Arc Check-In

A monthly, chaptered deep-dive video series on **Azure Arc for servers** — practical, screen-capture walkthroughs for server and infrastructure admins.

**Hub:** [aka.ms/the-arc-check-in](https://aka.ms/the-arc-check-in)

| #   | Month   | Track      | Episode                                                                    | Learn docs                                                                                            | YouTube | Blog  |
| --- | ------- | ---------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ------- | ----- |
| 1   | 2026-06 | Onboarding | [Onboarding Azure Arc at Scale](#episode-1--onboarding-azure-arc-at-scale) | [Learn](https://learn.microsoft.com/azure/azure-arc/servers/onboard-service-principal)                | _TBD_   | _TBD_ |
| 2   | 2026-06 | Updates    | Hotpatch free on Arc-enabled WS2025                                        | [Learn](https://learn.microsoft.com/windows-server/get-started/hotpatch)                              | _TBD_   | _TBD_ |
| 3   | 2026-07 | Onboarding | Service Attach Wizard                                                      | [Learn](https://learn.microsoft.com/azure/azure-arc/servers/onboard-portal)                           | _TBD_   | _TBD_ |
| 4   | 2026-07 | Updates    | Enabling Azure Update Manager (AUM)                                        | [Learn](https://learn.microsoft.com/azure/update-manager/overview)                                    | _TBD_   | _TBD_ |
| 5   | 2026-08 | Management | Create & remediate Azure Policy                                            | [Learn](https://learn.microsoft.com/azure/governance/policy/how-to/remediate-resources)               | _TBD_   | _TBD_ |
| 6   | 2026-08 | Security   | WS2016 ESU through Arc                                                     | [Learn](https://learn.microsoft.com/azure/azure-arc/servers/deliver-extended-security-updates)        | _TBD_   | _TBD_ |
| 7   | 2026-09 | Management | Machine Configuration (DSC v3)                                             | [Learn](https://learn.microsoft.com/azure/governance/machine-configuration/overview)                  | _TBD_   | _TBD_ |
| 8   | 2026-10 | Management | Inventory + Change Tracking                                                | [Learn](https://learn.microsoft.com/azure/automation/change-tracking/overview-monitoring-agent)       | _TBD_   | _TBD_ |
| 9   | 2026-10 | Security   | UAMI for Arc servers                                                       | [Learn](https://learn.microsoft.com/azure/azure-arc/servers/managed-identity-authentication)          | _TBD_   | _TBD_ |
| 10  | 2026-11 | Management | SSH & RDP                                                                  | [Learn](https://learn.microsoft.com/azure/azure-arc/servers/ssh-arc-overview)                         | _TBD_   | _TBD_ |
| 11  | 2026-11 | Updates    | Microsoft Connected Cache (MCC)                                            | [Learn](https://learn.microsoft.com/windows/deployment/do/waas-microsoft-connected-cache)             | _TBD_   | _TBD_ |
| 12  | 2026-12 | Management | Arc-Connected Configuration Manager                                        | [Learn](https://learn.microsoft.com/mem/configmgr/core/get-started/2024/technical-preview-2401)       | _TBD_   | _TBD_ |
| 13  | 2026-12 | Updates    | Hybrid patching end-to-end                                                 | [Learn](https://learn.microsoft.com/azure/update-manager/manage-arc-enabled-servers-programmatically) | _TBD_   | _TBD_ |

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
