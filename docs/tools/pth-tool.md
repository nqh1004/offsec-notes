# Pass-the-Hash Tool (SMB2 + NTLM, BCrypt HMAC-MD5)

See the technical breakdown at [Red Team → Pass-the-Hash](../red-team/pass-the-hash.md).

## What's different about this tool
- Hand-implements the NTLMv2 response using the Windows BCrypt API (HMAC-MD5) instead of relying on an existing NTLM library.
- Hand-builds the SMB2 Negotiate/Session Setup packets.

## Repo
- Link to the specific GitHub repo (if kept as a separate public repo)
