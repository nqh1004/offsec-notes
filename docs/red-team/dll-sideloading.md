# DLL Sideloading — Case Study: charmap.exe

## Context
Personal lab exercise: abusing charmap.exe (a legitimate built-in Windows application) to load a proxy DLL (`getuname.dll`) that executes Havoc C2 shellcode.

## Technique
1. **DLL Search Order Hijacking**: identify which DLL charmap.exe looks for, in what search order, and find a writable location in that order.
2. **Proxy DLL**: write `getuname.dll` to export the same functions the original binary expects, forwarding legitimate calls to avoid crashing the app, while inserting logic to load the shellcode.
3. **Payload delivery**: Havoc C2 shellcode is decoded/injected into the process.

## Why this technique works
- charmap.exe is a legitimate, built-in Windows binary → less likely to be flagged by AV when run.
- The technique falls under **Defense Evasion** (MITRE T1574.002 — DLL Side-Loading).

## Detection / Mitigation
- Monitor for unusual DLL loads from non-standard directories (Sysmon Event ID 7).
- Application allowlisting / code signing enforcement.
- EDR monitoring for proxy DLL export table mismatches.

## Note on publishing
> Only the technique and the call-flow diagram are described here; **the full proxy DLL source and shellcode loader are deliberately not included**, to avoid publishing a weaponized tool.

## References
-
