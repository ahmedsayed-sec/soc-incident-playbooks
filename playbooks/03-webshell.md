# Playbook: Web shell on a web server

**Owner:** SOC L2  **ATT&CK:** T1505.003 (Web Shell), T1190 (Exploit Public-Facing Application), T1059 (command execution)

## 1. Trigger and scope
- Web server process (`w3wp.exe`, `httpd`, `nginx`, `tomcat`) starts `cmd.exe`, `powershell`, `whoami`, `sh` or `bash`.
- A new or modified script file (`.aspx`, `.php`, `.jsp`) in a web root outside a release window.
- WAF or IDS alerts for command injection or file upload followed by requests to the uploaded file.

## 2. Triage (first 15 minutes)
1. **Is it real?** Check process creation logs: parent is the web server, command line shows recon (`whoami`, `ipconfig`, `net user`) or downloads.
2. **Find the file**: locate new or recently modified script files in the web root and upload directories. Compare to the last deployment or to a clean copy.
3. **Review web logs** for the file: first request time, client IPs, POST requests, odd parameters, user agents.
4. **Find the entry point**: what happened just before the first request to the shell? Look for exploit attempts, an upload endpoint, or a known CVE on that application.
5. **Check what the shell did**: process creation and network connections from the web server account, new users, new files, outbound traffic.

| Finding | Severity |
|---------|----------|
| Shell found, no evidence of use | P2 |
| Shell used for commands on a server | P1 |
| Server holds sensitive data or is domain-joined with privileged accounts | P1 |

## 3. Containment
- [ ] **Isolate the server** from the network, or at least block outbound traffic and inbound traffic except for investigation. Keep it powered on to keep memory evidence.
- [ ] **Block the attacker IPs** at the WAF and firewall (they often change, so do not rely on this alone).
- [ ] **Do not delete the shell yet.** Copy it with metadata first.
- [ ] Rotate credentials and secrets stored on the server (database passwords, API keys, service accounts).

## 4. Evidence to collect
- A copy of the web shell and file timestamps, with hashes
- Web server access and error logs for the full period
- Process and network logs for the web server account
- Memory image and disk snapshot if possible
- Application and OS versions for the vulnerability analysis

## 5. Escalation
- Escalate to the incident manager and the application owner. P1: also CISO.
- If the server has access to databases or internal networks, start a **lateral movement review** (authentication and SMB/RDP activity from this host).

## 6. Eradication and recovery
- Patch or fix the entry point before bringing the server back.
- Rebuild the server from a clean image if there is any sign of privilege escalation or persistence. Removing only the shell is not enough when the attacker ran commands.
- Restore the application from a trusted source, and add file integrity monitoring on the web root.

## 7. Ticket notes
Entry point and CVE (if known), timeline from first request to containment, shell hash and path, commands executed, accounts and data at risk, and lessons learned (WAF rules, patch gap, upload restrictions).
