# Task Scheduler COM CLI

A C++ CLI tool that mimics `schtasks.exe`, using the `ITaskService`/`ITaskFolder` COM interfaces directly instead of calling the existing binary.

## Why build this
- Understanding Task Scheduler at the COM API level helps with:
  - Spotting detection gaps (some EDRs only hook `schtasks.exe`, not the underlying COM API).
  - Deepening understanding of persistence via Scheduled Tasks (T1053.005).

## Implementation notes
> Fill in details: which interfaces were used, the task-creation flow...
