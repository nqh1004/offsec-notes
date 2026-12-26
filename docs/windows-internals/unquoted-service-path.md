# Unquoted Service Path (T1574.009)

**Status:** 🔄 In progress

## Technique overview
When a service's binPath contains spaces and is not wrapped in quotes, Windows will try to execute each path segment in order — allowing a malicious executable to be placed in an intermediate directory if write access is available.

## Example
```
C:\Program Files\Some Folder\service.exe
```
→ Windows tries, in order: `C:\Program.exe`, `C:\Program Files\Some.exe`, ...

## Exploitation steps
1. Find a service with an unquoted path containing spaces.
2. Check write permissions on intermediate directories.
3. Drop a malicious executable with the right name in the right location.
4. Restart the service.

## Detection / Mitigation
- Always quote the binPath when creating a service.
- Audit with `wmic service get name,displayname,pathname,startmode | findstr /i /v "C:\Windows\\"`.

## References
-
