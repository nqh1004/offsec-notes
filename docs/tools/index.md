# Tools I Built

A showcase of custom C++ (and other) tools written while learning red team techniques, to understand the underlying mechanics rather than just relying on off-the-shelf tools.

| Tool | Language | Purpose |
|---|---|---|
| [wmi_remote.cpp](wmi-remote.md) | C++ | Remote admin over WMI: recon, process mgmt, persistence |
| [SayHello](sayhello-rpc.md) | C++ | DCOM over named pipe — firewall bypass |
| [Task Scheduler COM CLI](task-scheduler-com.md) | C++ | schtasks.exe clone using ITaskService/ITaskFolder |
| [PTH Tool](pth-tool.md) | — | Pass-the-Hash over SMB2 + NTLM (BCrypt HMAC-MD5) |

!!! tip "Why build these from scratch instead of using Impacket/Mimikatz?"
    Reimplementing these tools builds a deeper understanding of the low-level protocols (SMB2 packet structure, COM/DCOM marshalling, the WMI DCOM interface) — knowledge that matters when later writing EDR bypasses or custom C2 implants.
