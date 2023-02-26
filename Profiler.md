DebugTools can record all methods invoked in a target process, including their parameters/return values. This is achieved by launching the target process with a collection of environment variables set that cause the .NET runtime to inject DebugTools' custom profiler into the target process that records this information, and transmits it to DebugTools via ETW.

The recommended way to inject the DebugTools Profiler into a brand new process is to use the `Start-DbgProfiler` cmdlet

```powershell
Start-DbgProfiler powershell
```
Upon launching the target process, `Start-DbgProfiler` will spin up a background thread to record all ETW events that are being transmitted from the profiler inside of the target process. While DebugTools allows you to toggle frame tracing on and off at will, certain events (such as new modules being loaded and new methods being JITted) will always be reported to the *profiler controller* ETW thread so that these constant values are known when you actually go to start profiling.

The following table lists the configuration parameters that are available when invoking the `Start-DbgProfiler` cmdlet

| Parameter                          | Description |
| ---------------------------------- | ----------- |
| ProcessName                        | Specifies the the process to launch. |
| Detailed                           | Specifies that detailed tracing should be performed, capturing method parameters and return values. |
| TraceStart                         | Instructs the profiler to begin recording frames immediately from process startup. |
| ValueDepth                         | Specifies the number of levels deep that objects should be traced when using Detailed tracing mode. By default, this value is 1. A level ValueDepth of 3 would record classes/structs, their fields, and their fields' fields. Object references representing some form of indirection do not count towards the value depth (e.g. in an `int*` the pointer indirection will be ignored to get to the underlying `int`. Each additional depth level has an exponential impact on performance. Note that while there is no limit as to the depth you can trace, in practice due to limitations of ETW, only 64KB of data can be recorded for each frame. |
| TargetProcess                      | Specifies that the profiler should only be injected into the specified process. e.g. `devenv.exe`. Allows you to prevent the profiler from being injected into child processes created by the target process (which will inherit the environment variables of the parent process), or doing the opposite, and only attaching to a given child process, not the target process that you actually launch. |
| Dbg                                | Indicates that the Visual Studio instance that is debugging DebugTools should attach to the target process as well. If you are not debugging DebugTools in Visual Studio, this parameter should not be used. |
| IgnoreDefaultBlacklist             | Instructs the profiler to ignore the default module blacklist. The default module blacklist consists of core modules which generate excessive amounts of noise because they're used absolutely everywhere (think `mscorlib` levels of usage). The list of blacklisted modules/module paths can be found [here](https://github.com/lordmilko/DebugTools/blob/master/src/Profiler/CCorProfilerCallback.cpp#L684) |
| ModuleWhitelist                    | |
| ModuleBlacklist                    | |
| DisablePipe                        | |
| IncludeUnknownUnmanagedTransitions | |
| Minimized                          | |