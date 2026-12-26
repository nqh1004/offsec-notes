# Pass-the-Hash over SMB2/NTLM

## Context
Custom tool: performs Pass-the-Hash authentication over the SMB2 protocol, using NTLM with HMAC-MD5 (via the Windows BCrypt API).

## Technique
1. Obtain an NTLM hash (from SAM, NTDS.dit, or an LSASS dump).
2. Use the hash instead of a plaintext password in the NTLMSSP authentication exchange.
3. Establish an SMB2 session with the hash to access resources (shares, admin$, named pipes...).

## Notable implementation details
- Uses **BCrypt HMAC-MD5** to compute the NTLMv2 response instead of calling an off-the-shelf NTLM library.
- Hand-builds the SMB2 Negotiate/Session Setup packets.

## Detection / Mitigation
- Monitor for unusual logon type 3 events combined with NTLM (Event ID 4624, Logon Type 3, Authentication Package NTLM).
- Disable NTLM where possible, prefer Kerberos.
- Credential Guard to protect LSASS.

## References
-
