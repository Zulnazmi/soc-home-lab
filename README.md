# SOC Home Lab

> **Status: in progress (started November 2026).** This README is the build plan. Each section is filled in with screenshots and write-ups as it is completed.

A home Security Operations Centre (SOC) lab for practising detection and alert investigation. A Wazuh SIEM collects logs from Windows and Linux machines, attacks are run from Kali Linux, and every alert is investigated and written up as a SOC analyst would.

## Goals
- Deploy and run a SIEM (Wazuh) with endpoint agents
- Generate realistic attack traffic and find it in the logs
- Write detection rules and map findings to MITRE ATT&CK
- Practise writing clear incident investigation reports

## Architecture (planned)

| Machine | Role | Resources |
|---|---|---|
| Ubuntu Server 24.04 | Wazuh manager, indexer and dashboard | 4–6 GB RAM, 2 vCPU |
| Windows 10 | Victim endpoint with Sysmon and the Wazuh agent | 3 GB RAM, 2 vCPU |
| Ubuntu Server | Victim Linux endpoint with SSH and the Wazuh agent | 1 GB RAM, 1 vCPU |
| Kali Linux | Attacker | 2 GB RAM, 2 vCPU |

All machines run in VirtualBox on an isolated NAT network. A topology diagram will be added in `/diagrams`.

## Build plan
- [ ] VirtualBox and an isolated lab network
- [ ] Wazuh all-in-one install; dashboard reachable
- [ ] Windows 10 endpoint with Sysmon (SwiftOnSecurity config) and the Wazuh agent
- [ ] Linux endpoint with SSH and the Wazuh agent
- [ ] Kali attacker connected to the lab network

## Attack scenarios and write-ups
| # | Scenario | ATT&CK | Write-up |
|---|---|---|---|
| 1 | SSH brute force with Hydra against the Linux endpoint | T1110 Brute Force | _planned_ |
| 2 | Network scan with Nmap against both endpoints | T1046 Network Service Discovery | _planned_ |
| 3 | Suspicious PowerShell (encoded command, download cradle with a harmless file) | T1059.001 PowerShell | _planned_ |

Each write-up in `/writeups` covers: what happened, the evidence (alerts and log lines), the ATT&CK technique, and the response I would take.

## Custom detection
- [ ] A Wazuh rule for repeated failed logins followed by a success from the same IP (possible compromise), saved in `/rules`
- [ ] A comparison with my own [log-analyzer](https://github.com/Zulnazmi/log-analyzer), run on the same auth.log

## Repository layout (planned)
```
diagrams/   network and lab topology
writeups/   one markdown report per attack scenario
rules/      custom Wazuh rules
screenshots/
```

## Ethics
All attacks run only inside this isolated lab, against machines I own.
