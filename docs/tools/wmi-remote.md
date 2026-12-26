# wmi_remote.cpp

A C++ tool for remote administration via WMI.

## Features
- Remote system recon via WMI queries
- Remote process management (create/kill)
- Persistence via WMI Event Subscription
- Some defense evasion, leveraging WMI as a legitimate system component

## Architecture
- Uses the COM/DCOM API (`CoInitializeEx`, `CoCreateInstance`, `IWbemLocator`, `IWbemServices`) to connect to a remote WMI namespace.

## Implementation notes
> Fill in details: authentication handling (NTLM level), WMI classes used, error handling...

## Repo
- Link to the specific GitHub repo (if kept as a separate public repo): `github.com/nqh1004/...`
