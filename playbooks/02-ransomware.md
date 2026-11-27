# Playbook: Ransomware

**Owner:** SOC L2 with the incident manager  **ATT&CK:** T1486 (Data Encrypted for Impact), T1490 (Inhibit System Recovery), T1021 (lateral movement), T1567 (exfiltration)

## 1. Trigger and scope
- EDR ransomware or mass-encryption detection, many file renames with a new extension, a ransom note, shadow copy deletion (`vssadmin delete shadows`, `wbadmin delete`), or users reporting files that will not open.
- Always treat as **P1 until proven otherwise**. Notify the incident manager at once.

## 2. Triage (first 15 minutes)
1. **Which hosts show encryption now?** Use EDR, file server alerts and user reports. Note the first affected host and the time (patient zero candidate).
2. **Is it still spreading?** Look for new hosts every few minutes. Check SMB write activity from the suspect host to file shares.
3. **What is the ransom note?** Record the name and group name or extension. This helps identify the family. Do not contact the attackers.
4. **Are backups safe?** Confirm backup servers and immutable copies are untouched. Ask the backup owner now.
5. **Was data stolen first?** Look for large outbound transfers, archive tools (7z, rar) and cloud sync or file transfer tools in the days before.

## 3. Containment (speed over perfection)
- [ ] **Isolate affected hosts** with EDR network containment. Do not power off unless instructed: memory evidence is lost, but if encryption is active and isolation is not possible, powering off may be the lesser harm. Decide with the incident manager.
- [ ] **Disable the compromised accounts** and any account used on patient zero. Reset privileged credentials (domain admins, service accounts) from a clean machine.
- [ ] **Block the spread**: disable SMB between segments if possible, block the attacker IPs and domains, disable remote admin tools that are not needed.
- [ ] **Protect backups**: disconnect backup repositories from the network and verify immutability.
- [ ] **Do not reboot or clean** affected machines yet, and do not run decryptors found online.

## 4. Evidence to collect
- Ransom note and a few encrypted sample files (with the original names)
- EDR timeline for patient zero, process trees, and the binary hash
- Memory image of an affected host if available before shutdown
- Authentication logs for domain admin and VPN activity in the last 7 days
- Firewall and proxy logs for outbound transfers

## 5. Escalation
- **Incident manager, IT leadership and the CISO immediately.**
- Legal, compliance and communications. Regulators and customers may need notification within legal deadlines.
- Cyber insurance provider and external IR retainer if one exists.
- Law enforcement and national CERT as per policy. The decision to pay or not is made by leadership with legal advice, never by the SOC.

## 6. Eradication and recovery
- Find and close the entry point (exposed RDP/VPN, phishing, unpatched edge device) and the persistence (new accounts, scheduled tasks, services, remote tools).
- Rebuild affected systems from known-good images, restore data from clean backups, and reset all credentials that touched the compromised hosts.
- Monitor closely for re-infection for at least 30 days.

## 7. Ticket notes
Timeline, patient zero, family and note text, affected hosts and data, containment actions with times, backup status, decisions by leadership, and recovery steps. Lessons learned: segmentation, backup isolation, patching, and detection gaps.
