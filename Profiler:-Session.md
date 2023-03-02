## Management

When you begin profiling a process using the `Start-DbgProfiler` cmdlet, this creates a *profiler session* within your *profiler controller* PowerShell prompt. Many cmdlets provided by DebugTools require a profiler session to be specified so they know which session to operate on.

For simplicity, DebugTools allows invoking cmdlets that operate on a session without explicitly specifying a session to the cmdlet. When a session is not explicitly specified, DebugTools will attempt to determine an implicit session to use, according to the following heuristic

* Is there a session targeting a single live process?
* Is there a session targeting a single dead process?
* Are there any dead processes? If so use the last one
* Is there a Global Profiler Session?

If a profiler session is found, or multiple sessions targeting live processes are found, an exception will be thrown. The list of profiler sessions known to DebugTools can be retrieved using the `Get-DbgProfiler` cmdlet.

```powershell
C:\> Get-DbgProfiler
```
`Get-DbgProfiler` allows specifying a wildcard expression specifying the process name to filter by as well as the `-Id` of the process ID to filter by.

By default, `Get-DbgProfiler` will only return sessions belonging to live processes. To list sessions belonging to all processes, specify `-Force`. To retrieve the Global Profiler Session (if DebugTools has been notified of one) specify `-Global`

```powershell
# Attempt to retrieve the Global Profiler Session. Will output nothing if
# this session does not exist.
C:\> Get-DbgProfiler -Global
```