# Playbook: Compromised user account

**Owner:** SOC L1/L2  **ATT&CK:** T1078 (Valid Accounts), T1110 (Brute Force), T1621 (MFA Request Generation), T1114 (Email Collection)

## 1. Trigger and scope
- Impossible travel, sign-in from a new country or anonymizer, MFA fatigue (many push prompts), sign-in after many failures, a credential leak report, or a user who reports activity they did not do.

## 2. Triage (first 15 minutes)
1. **Review the sign-ins** for the last 7 days: IPs, countries, devices, user agents, applications, and results (success, MFA required, failure).
2. **Ask the user** (by phone, not by email from the same account): were they travelling, using a VPN, or did they approve an unexpected MFA prompt?
3. **Look for attacker actions after sign-in**: new inbox rules, forwarding, OAuth app consents, mailbox searches, file downloads, password or MFA method changes.
4. **Check privilege**: admin, finance, executive or service accounts raise severity.
5. **Check other accounts** from the same source IP.

| Finding | Severity |
|---------|----------|
| Failed attempts only | P4 |
| Success from suspicious IP, no further activity | P3 |
| Confirmed unauthorized access, mailbox or data access | P2 |
| Privileged account, or data theft, or BEC fraud attempt | P1 |

## 3. Containment
- [ ] **Revoke all sessions and refresh tokens**, then **reset the password** (reset first can leave tokens valid).
- [ ] **Review and reset MFA methods.** Remove methods the user did not add.
- [ ] **Remove malicious inbox rules, forwarding, delegates and OAuth consents.**
- [ ] Block the source IPs and add a conditional access rule if a pattern exists.
- [ ] Notify the user and their manager. If the account sent fraud emails, notify recipients through the proper channel.

## 4. Evidence to collect
- Sign-in logs and audit logs for the account (export before retention ends)
- Mailbox rules and forwarding settings before removal
- Sent items and messages the attacker sent
- List of files and sites accessed

## 5. Escalation
- Incident manager for P2 and above.
- Finance and legal if payments or sensitive data are involved (BEC).
- Privacy or compliance lead if personal data was accessed.

## 6. Eradication and recovery
- Find the cause: phishing, password reuse, infostealer, or MFA fatigue. If infostealer, treat the endpoint as compromised too.
- Enforce phishing-resistant MFA for the user, and check whether the same password was used elsewhere.
- Monitor the account for 14 days.

## 7. Ticket notes
Timeline of malicious sign-ins, attacker actions, scope of data access, actions taken with times, root cause and prevention.
