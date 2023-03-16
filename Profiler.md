### Contents
* **Overview**
* [[Session|Profiler:-Session]]
    * [[Management|Profiler:-Session#management]]
    * [[Detailed|Profiler:-Session#detailed]]
    * [[Blacklist/Whitelist|Profiler:-Session#blacklistwhitelist]]
    * [[Global Session|Profiler:-Session#global-session]]
    * [[Parameters|Profiler:-Session#parameters]]
    * [[Troubleshooting|Profiler:-Session#troubleshooting]]
* [[Tracing|Profiler:-Tracing]]
    * [[Normal|Profiler:-Tracing#normal-trace]]
    * [[Watch|Profiler:-Tracing#watch-trace]]
* [[Analysis|Profiler:-Analysis]]
    * [[Methods|Profiler:-Analysis#methods]]
    * [[Frames|Profiler:-Analysis#frames]]
        * [[Unique|Profiler:-Analysis#unique]]
    * [[Exceptions|Profiler:-Analysis#exceptions]]

## Overview

DebugTools can record all methods invoked in a target process, including their parameters/return values. This is achieved by launching the target process with a collection of environment variables set that cause the .NET runtime to inject DebugTools' custom profiler into the target process that records this information, and transmits it to DebugTools via ETW.

The flow of a profiling session typically goes as follows

1. Launch a process under the control of the profiler
2. Begin a trace
3. Stop the trace and review the results

Steps 2 and 3 can then be repeated as necessary as long as the target process remains active.

The easiest way to launch a process under the control of the profiler is to use the `Start-DbgProfiler` cmdlet

```powershell
Start-DbgProfiler powershell
```

DebugTools provides a number of settings that can be configured to control how the profiler operates. For more information, please see the following articles

* [[Session Management|Profiler:-Session]]
* [[Tracing|Profiler:-Tracing]]
* [[Analysis|Profiler:-Analysis]]