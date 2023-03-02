## Getting Started

DebugTools can record all methods invoked in a target process, including their parameters/return values. This is achieved by launching the target process with a collection of environment variables set that cause the .NET runtime to inject DebugTools' custom profiler into the target process that records this information, and transmits it to DebugTools via ETW.

The typical flow of a profiling session typically goes as follows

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

## Overview



The recommended way to inject the DebugTools Profiler into a brand new process is to use the `Start-DbgProfiler` cmdlet

```powershell
C:\> Start-DbgProfiler powershell
```
Upon launching the target process, `Start-DbgProfiler` will spin up a background thread to record all ETW events that are being transmitted from the profiler inside of the target process. While DebugTools allows you to toggle frame tracing on and off at will, certain events (such as new modules being loaded and new methods being JITted) will always be reported to the *profiler controller* ETW thread so that these constant values are known when you actually go to start profiling.

## Detailed

For performance reasons, by default, DebugTools only records frame invocation information. In order to record the parameters/return values that are passed to and from each function, the profiler must be started in *detailed* tracing mode.

DebugTools understands how to trace any type of object that is passed to or from a method. In the case of classes and structs, DebugTools will enumerate all of the fields defined on the object that was passed in, and then recursively trace the next level of values. Given each field member may point to another class or struct with its own field members, this can exponentially grow to encompass a large number of objects very quickly. And given all of this work is performed every time a method is invoked, in a complex application (such as Visual Studio) you can very quickly bring the entire program to a standstill.

To deal with this challenge, DebugTools allows you to specify the maximum number of levels it should recurse when tracing parameter/return values.

```powershell
# Record classes/structs, their fields, and their fields' fields
C:\> Start-DbgProfiler powershell -Detailed -ValueDepth 3
```

By default, `-ValueDepth` is `1`. Object references representing some form of indirection do not count towards the value depth:

* In `int*`, the pointer indirection is ignored to ensure we get the underlying `int`
* If a parameter or field takes a value of type `object`, this indirection is followed to record the actual type of object that has been specified
* If an Array or SZArray has been specified, the array is always inspected to record the objects inside of it

Note that while theoretically an infinite number of value levels can be traversed, in practice, due to limitations of ETW, only 64KB of data can be recorded for each frame. Attempting to exceed the length of the DebugTools Profiler uses to record ETW events will leave the recorded data in a corrupt state, and the *profiler controller* will ignore all of the parameter or return value data that was recorded for the frame.

## Blacklist/Whitelist

Each method that is profiled adds a performance hit to the target process. In a massive program like Visual Studio, profiling every single method not only will bring the program to a standstill, but also inevitably lead to your computer running out of memory from all the frame information the *profiler controller* has recorded.

In order to improve performance, DebugTools allows specifying a blacklist and a whitelist of modules that should be processed. When a module has been blacklisted, none of the methods within it will be recorded as having been invoked whenever they are called. As far as DebugTools is concerned, these frames simply never existed. If you have a sequence of method calls A -> B -> C, if the module containing method B is blacklisted, DebugTools will report to you that the invocation was A -> C.

A whitelist is a list of module patterns that should *not* be blacklisted. As such, attempting to whitelist a module that was never blacklisted to begin with will have no effect. To exclusively profile a given module, you must first blacklist *all* modules, then whitelist just the modules you are interested in profiling.

```powershell
# Only profile methods within System.Management.Automation.dll
C:\> Start-DbgProfiler powershell -ModuleBlacklist * -ModuleWhitelist System.Management.Automation.dll
```

Blacklists/whitelists may consist of simple wildcard expressions describing the module names that should be matched. The following table lists some examples of module values that can be specified

| Value     | Description                                                     |
| --------- | --------------------------------------------------------------- |
| `*`       | Matches all modules                                             |
| `Foo.dll` | Match the module named `Foo.dll`, ignoring case                 |
| `Foo`     | Match the module named `Foo.dll`, ignoring case                 |
| `*foo*`   | Match all modules whose module name or file path contains "foo" |

StartsWith or EndsWith expressions (`Foo*`, `*Foo`) are not allowed.

By default, DebugTools automatically blacklists system modules containing an excessive number of methods that would otherwise slow down your program. The list of blacklisted modules/module paths that are blacklisted by default can be found [here](https://github.com/lordmilko/DebugTools/blob/master/src/Profiler/CCorProfilerCallback.cpp#L684). Individual modules included in the default module blacklist can be included by specifying them to `-ModuleWhitelist`. To ignore the default module blacklist, specify `-IgnoreDefaultBlacklist`.

After having launched a profiled process, the following command can be used at any time to gauge which modules contain the highest number of methods that are being profiled by DebugTools.

```powershell
C:\> Get-DbgProfilerMethod | group ModuleName | sort count -desc | select -first 10
```

## Parameters

The following table lists the configuration parameters that are available when invoking the `Start-DbgProfiler` cmdlet

| Parameter                          | Description |
| ---------------------------------- | ----------- |
| ProcessName                        | Specifies the the process to launch. |
| Detailed                           | Specifies that detailed tracing should be performed, capturing method parameters and return values. |
| TraceStart                         | Instructs the profiler to begin recording frames immediately from process startup. |
| ValueDepth                         | Specifies the number of levels deep that objects should be traced when using Detailed tracing mode. |
| TargetProcess                      | Specifies that the profiler should only be injected into the specified process. e.g. `devenv.exe`. Allows you to prevent the profiler from being injected into child processes created by the target process (which will inherit the environment variables of the parent process), or doing the opposite, and only attaching to a given child process, not the target process that you actually launch. |
| Dbg                                | For development purposes only. Indicates that the Visual Studio instance that is debugging DebugTools should attach to the target process as well. If you are not debugging DebugTools in Visual Studio, this parameter should not be used. |
| IgnoreDefaultBlacklist             | Instructs the profiler to ignore the default module blacklist. |
| ModuleWhitelist                    | Specifies the module patterns to *not* blacklist amongst the amongst the module patterns you have specified *to* blacklist. |
| ModuleBlacklist                    | Specifies the module patterns to blacklist, excluding all methods within these modules from profiling. |
| DisablePipe                        | For development purposes only. Instructs DebugTools to not attempt to establish a named pipe connection to the target process. |
| IncludeUnknownUnmanagedTransitions | Specifies whether unmanaged transition frames belonging to methods we aren't tracing should otherwise be included in the trace output. |
| Minimized                          | Specifies whether the target process should be started minimized |