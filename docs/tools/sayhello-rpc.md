# SayHello — DCOM over Named Pipe

A project demonstrating DCOM transport over a named pipe instead of the default RPC/TCP transport, used as a firewall-bypass technique.

## The idea
- DCOM defaults to RPC over TCP (port 135 + dynamic range) — easily blocked by firewall rules.
- Named pipe transport (`ncacn_np`) uses SMB (port 445) as the carrier — typically open within internal Windows networks.

## Repo
- `github.com/nqh1004/sayhello` (or your actual link)
