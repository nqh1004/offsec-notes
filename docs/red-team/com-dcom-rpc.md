# COM/DCOM/RPC Abuse

## Project: SayHello
DCOM over named pipe transport — used as a technique to bypass firewalls (instead of standard DCOM over RPC/TCP port 135 + dynamic range, switching to named pipe transport, which is typically more allowlisted inside internal networks).

## Underlying concepts
- **COM**: an object model that allows method calls between processes.
- **DCOM**: extends COM over the network, using RPC as the default transport.
- **Named pipe transport**: COM can use a named pipe (`\\.\pipe\...`) instead of TCP — less likely to be blocked by port-based firewall rules.

## Red team application
- Lateral movement without needing to open the dynamic RPC port range.
- Several classic lateral movement techniques abuse DCOM (MMC20.Application, ShellWindows, ShellBrowserWindow).

## Detection / Mitigation
- Monitor for unusual named pipe creation (Sysmon Event ID 17/18).
- Monitor DCOM launch events (Event ID 10016).

## References
-
