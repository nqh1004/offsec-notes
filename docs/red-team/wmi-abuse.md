# WMI Abuse & Persistence

## Tool: wmi_remote.cpp
Custom C++ tool for remote administration via WMI: recon, process management, persistence, and defense evasion.

## Key capabilities
1. **Recon**: query WMI classes (Win32_Process, Win32_OperatingSystem, Win32_Service...) to gather information from a remote system.
2. **Process management**: create/kill remote processes via `Win32_Process.Create`.
3. **Persistence**: WMI Event Subscription (`__EventFilter`, `__EventConsumer`, `__FilterToConsumerBinding`) — a well-known persistence technique, notable for being largely fileless.
4. **Defense evasion**: WMI is a legitimate, built-in Windows management component, so traffic over DCOM/RPC blends more easily into normal system baselines.

## MITRE ATT&CK mapping
- T1047 — Windows Management Instrumentation
- T1546.003 — Event Triggered Execution: WMI Event Subscription

## Detection / Mitigation
- Use Sysmon + the WMI-Activity Operational log to detect unusual `__EventFilter`/`__EventConsumer` creation.
- Disable remote WMI access where not needed (firewall rule, DCOM permissions).

## References
-
