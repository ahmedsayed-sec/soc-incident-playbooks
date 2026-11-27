# Playbook: Phishing

**Owner:** SOC L1/L2  **ATT&CK:** T1566.001 (attachment), T1566.002 (link), T1598 (info gathering)

## 1. Trigger and scope
- User reports a suspicious email, or the mail gateway or EDR flags a message, link or attachment.
- Covers credential phishing, malware attachments, business email compromise attempts and QR/link lures.
- If a user has already entered credentials or opened an attachment, also open the [compromised account](04-compromised-account.md) or [endpoint malware](05-endpoint-malware.md) playbook.

## 2. Triage (first 15 minutes)
1. **Get the original message** as `.eml` (not a screenshot or forward). Headers matter.
2. **Check the sender**: From, Reply-To and Return-Path domains. Do SPF, DKIM and DMARC pass? Is it a lookalike domain?
3. **Extract artifacts**: URLs (check where the link really goes, not the text), attachment names and hashes, sending IP.
4. **Check reputation** in a safe way: URL and hash lookups in VirusTotal or a sandbox, domain age, internal threat intel. Do not open the link on a work device.
5. **Scope**: search the mail gateway or SIEM for the same sender, subject, URL or attachment hash. Who else received it? Who clicked? (proxy and DNS logs)
6. **Impact check**: did anyone click, enter credentials or open the attachment? Check proxy logs for the URL, sign-in logs for the user, and EDR for the attachment hash.

| Finding | Severity |
|---------|----------|
| Blocked or nobody interacted | P4 |
| Delivered to many, clicks but no credentials/execution | P3 |
| Credentials entered or attachment executed | P2 |
| Executive targeted, or lateral movement or data theft seen | P1 |

## 3. Containment
- [ ] **Purge** the message from all mailboxes (mail admin or gateway tool). Record the count removed.
- [ ] **Block** the sender domain, the URLs (proxy, DNS filter) and the attachment hash (EDR).
- [ ] If credentials were entered: **reset the password, revoke sessions and tokens, review MFA methods and mailbox rules** for the user.
- [ ] If an attachment ran: **isolate the host** via EDR and follow the endpoint malware playbook.
- [ ] Notify the user of what happened and what not to do (do not forward the email, do not delete it until evidence is saved).

## 4. Evidence to collect
- Original `.eml` with full headers
- Attachment (in a password-protected archive) and its hashes
- Proxy, DNS and sign-in log entries for affected users
- Screenshot of the landing page taken from a sandbox
- List of recipients and clickers

## 5. Escalation
- Escalate to L2/incident manager for any P2 or higher.
- Notify the user's manager and legal/compliance if data may have left the organization.
- Report the phishing domain to the registrar/host and to the impersonated brand where appropriate.

## 6. Eradication and recovery
- Remove inbox rules, forwarding addresses and OAuth app consents the attacker may have added.
- Confirm no new sign-ins from unfamiliar IPs for 7 days.
- Add detection for the lure (subject pattern, sender infrastructure) if it is likely to return.

## 7. Ticket notes
Timeline (UTC), recipients, clickers, indicators (URLs, domains, IPs, hashes), actions taken with times, final verdict, and one lesson (for example, "gateway let through a lookalike domain registered 2 days ago").
