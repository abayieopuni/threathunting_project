# Scenario 1: Devices Accidentally Exposed to the Internet — Preparation

## Scope
- **Environment focus:** Shared services cluster (DNS, Domain Services, DHCP, etc.).
- **Assets in scope:** All VMs in the shared services resource group/VNet.
- **Time window:** Last 14 days (adjust later if needed).
- **Data sources (primary):** DeviceInfo, DeviceLogonEvents (Sentinel/MDE tables).
- **Threat behaviors:** External brute-force attempts → success → lateral movement risk.

## Hypothesis
Older VMs with weak/legacy policies (no account lockout) were briefly exposed to the public internet. During this window, external actors repeatedly attempted logons, and at least one attempt succeeded (pattern: many failures from the same external IP, followed by a successful interactive logon).

## Hunting Questions
1. Which shared-services VMs were reachable from the internet during the window?
2. Which VMs/users show a spike in failed logons from **external** IPs?
3. Do we see a **failed→failed→…→success** pattern from the same IP/user/host within ≤ 10 minutes?
4. After a success, what processes and connections occurred on that host within ±30 minutes?

## Success Criteria (Evidence We Want)
- List of exposed VMs (names, IPs) with external failed logons.
- One or more sequences proving brute-force success (failures → success).
- Timeline around the success (logon type, processes, network activity).
- Mapped to MITRE ATT&CK (T1110 Brute Force; possible T1078 Valid Accounts; T1059 Execution; etc.).

## Out-of-Scope / Assumptions
- We assume DeviceInfo and DeviceLogonEvents have data for the window.
- If DeviceNetworkEvents / Process events exist, we’ll use them in later phases.
