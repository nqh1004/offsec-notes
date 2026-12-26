# Windows Authentication Architecture

## Goal
Understand the Windows authentication flow to know where to attack/detect: NTLM, Kerberos, SSPI, LSA, UAC token filtering.

## 1. NTLM
- Challenge-response flow:
- Exploitable weaknesses (relay, PtH):

## 2. Kerberos
- AS-REQ / TGT / TGS flow:
- Related attack surfaces (Kerberoasting, AS-REP roasting, golden/silver ticket):

## 3. SSPI (Security Support Provider Interface)
- Acts as the intermediary between applications and the auth mechanism (NTLM/Kerberos):

## 4. LSA (Local Security Authority)
- LSASS — where credentials are stored in memory:
- Why it's a prime target for credential dumping (Mimikatz, etc.):

## 5. UAC Token Filtering (KB951016)
- The filtered token mechanism on remote network logons:
- Impact on local admin exploitation over SMB/WMI:

## References
-
