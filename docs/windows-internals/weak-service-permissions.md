# Weak Service Permissions (T1574.010)

**Status:** ✅ Lab/practice completed

## Technique overview
When a Windows service's ACL allows a low-privileged user to modify its binary path, configuration, or registry key, an attacker can gain SYSTEM once the service restarts under a higher privilege.

## Exploitation steps (general)
1. Enumerate services with weak write permissions:
   ```powershell
   # e.g. accesschk, PowerUp, winPEAS
   ```
2. Identify a service running as LocalSystem / a higher privilege than the current user.
3. Modify the binPath or replace the binary.
4. Restart the service (or wait for reboot) → code execution under the service's privilege.

## Detection / Mitigation
- Audit service ACLs with `sc sdshow`, `accesschk -uwcqv`.
- Apply least privilege to service accounts.
- Monitor changes to `HKLM\SYSTEM\CurrentControlSet\Services\*`.

## Lab notes
> Fill in the specific lab/CTF details here (machine name, tools used, outcome).

## References
-
