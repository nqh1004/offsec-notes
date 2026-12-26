# HTB: Support — Full AD Attack Chain

**Platform:** HackTheBox · **Status:** ✅ Completed (SYSTEM)

## Summary
Full chain exploitation from SMB enumeration to SYSTEM via RBCD (Resource-Based Constrained Delegation).

## 1. Recon
- SMB enumeration (null session / valid creds if available):

## 2. Foothold
- Found a .NET binary → reverse engineered it (decompile).
- Decoded a string: base64 + XOR, key = `"armando"`.
- The decoded string contains a credential used to query LDAP.

## 3. Credential Recovery via LDAP
- Used the recovered credential to bind to LDAP and find additional user/attribute information.

## 4. Initial Access
- evil-winrm with the recovered credential → foothold on the host.

## 5. Privilege Escalation — RBCD
- Found `GenericAll` on the DC computer object.
- Set up Resource-Based Constrained Delegation:
  1. Create a fake computer account (impacket `addcomputer.py`).
  2. Set `msDS-AllowedToActOnBehalfOfOtherIdentity` to point at the fake computer account (impacket `rbcd.py`).
  3. Request an S4U2Self/S4U2Proxy service ticket (impacket `getST.py`).
  4. Use the ticket to impersonate Administrator → SYSTEM on the DC.

## Tools used
- impacket suite (`addcomputer.py`, `rbcd.py`, `getST.py`, `psexec.py`/`wmiexec.py`)

## Lessons learned
- Always check for unusual ACLs on computer objects (`GenericAll`, `GenericWrite`, `WriteDacl`) — BloodHound is the key tool for spotting this path.
- Basic .NET binary reverse engineering (dnSpy/ILSpy) is a necessary skill even in AD-focused pentests.

## References
- MITRE ATT&CK T1558 — Steal or Forge Kerberos Tickets
