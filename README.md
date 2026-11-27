# soc-incident-playbooks

Incident response playbooks written from the point of view of an L1/L2 SOC analyst. Each one is a checklist you can follow at 3 a.m.: what triggers it, how to triage in the first 15 minutes, how to decide severity, what to contain, what evidence to keep, when to escalate, and what to write in the ticket.

These are based on common industry practice (NIST SP 800-61 phases, MITRE ATT&CK, and public guidance such as CISA's incident response playbooks). They are templates. Replace the placeholders (tool names, team contacts, thresholds) with what your organization actually uses, and have them reviewed by whoever owns your IR process.

## Playbooks

| Playbook | Use when | ATT&CK |
|----------|----------|--------|
| [Phishing](playbooks/01-phishing.md) | A user reports or a gateway flags a suspicious email, link or attachment | T1566 |
| [Ransomware](playbooks/02-ransomware.md) | Mass file encryption, ransom note, or EDR ransomware detection | T1486, T1490 |
| [Web shell](playbooks/03-webshell.md) | Web server spawns a shell, or an unknown script appears in a web root | T1505.003, T1190 |
| [Compromised account](playbooks/04-compromised-account.md) | Impossible travel, MFA fatigue, suspicious sign-in, or credential leak | T1078, T1110 |
| [Malware on endpoint](playbooks/05-endpoint-malware.md) | EDR/AV detection that is not clearly a false positive | T1204, T1059 |
| [Template](playbooks/00-template.md) | Starting point for a new playbook | |

## Severity guide used across playbooks

| Level | Meaning | Response target (example) |
|-------|---------|---------------------------|
| P1 Critical | Active attack on critical systems, data theft or encryption in progress | Start now, notify incident manager immediately |
| P2 High | Confirmed compromise of a user or host, spread possible | Start within 30 minutes |
| P3 Medium | Suspicious activity, no confirmed impact | Start within 4 hours |
| P4 Low | Informational or blocked attempt | Next business day |

Targets differ between organizations. Use your own SLA.

## How to read a playbook

1. **Trigger and scope**: confirm this playbook is the right one.
2. **Triage questions**: answer these first. They decide severity.
3. **Containment**: stop the spread. Prefer reversible actions and record the time of each.
4. **Evidence**: what to collect before it disappears.
5. **Escalation**: when to wake someone.
6. **Eradication and recovery**: usually owned by IT and the incident manager, with SOC support.
7. **Ticket notes and lessons learned**.

## General rules for every incident

- Write down times in UTC and note who did what. The timeline is the report.
- Do not delete evidence. Preserve first, clean later.
- Do not contact the attacker or visit malicious links from a work machine.
- Do not discuss the incident outside the agreed channel. Share on a need-to-know basis.
- When unsure, escalate. A false alarm costs less than a missed incident.

## Contributing / feedback

Open an issue with corrections or additions. If you have run similar playbooks in practice, I would like to hear what steps were missing.

MIT licensed.
