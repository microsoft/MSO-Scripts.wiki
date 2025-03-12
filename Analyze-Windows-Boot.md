## Under Construction ##

### **_Why is Windows taking so long to start!?_** ###

The Windows AutoLogger provides a way to track virtually any type of system activity as the OS initializes and signs you in.

## <u>The Short Story</u> ##

The Windows Performance Recorder (WPR)\* provides an easy way to set up a [Windows AutoLogger session](https://learn.microsoft.com/en-us/windows/win32/etw/configuring-and-starting-an-autologger-session) to track system activity during the next OS restart and sign-in.

The MSO-Scripts resources can be used to further facilitate creating and analyzing AutoLogger traces.

\* _WPR.exe is a built-in part of Windows 10/11+, or the [ADK](https://aka.ms/adk)'s Windows Performance Toolkit._

## <u>Quick Start</u> ##

Clone, or download and unzip [MSO-Scripts](../archive/refs/heads/main.zip).<br/>
Open an _Administrator_ Terminal or PowerShell or CMD window.<br/>

\# Set the current directory to the root of the MSO-Scripts installation.<br/>
`cd `_MSO-Scripts_

\# Configure the Windows Autologger to trace CPU & Network activity via ETW at OS Restart.<br/>
`wpr.exe -BootTrace -AddBoot ".\WPRP\CPU.wprp!CPU-SampleOnly" -AddBoot ".\WPRP\Network.15002.wprp!NetworkMain"`

\# Restart Windows immediately.<br/>
`shutdown -r -t 0`

Back in the Administrator command window...

\# End tracing, and capture the ETW Log.<br/>
`wpr.exe -BootTrace -StopBoot "c:\PerfLogs\MSO-Trace-CPU_Network.etl"`

\# Use MSO-Scripts to configure and launch WPA to view the CPU activity.<br/>
_MSO-Scripts_\\`TraceCPU View -Path "c:\PerfLogs\MSO-Trace-CPU_Network.etl"`<br/>

\# Use MSO-Scripts to configure and launch WPA to view the Network activity.<br/>
_MSO-Scripts_\\`BETA\TraceNetwork View -Path "c:\PerfLogs\MSO-Trace-CPU_Network.etl"`

## <U>The Long Story</u> ##

Early in the Windows boot sequence, [the Windows AutoLogger system](https://learn.microsoft.com/en-us/windows/win32/etw/configuring-and-starting-an-autologger-session) enumerates the subkeys the Windows Registry key:<br/>
`HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\WMI\Autologger\...`<br/>
For each subkey which contains the value Start=1, the AutoLogger reads its configuration and enables its tracing.

> [!NOTE]
> On some systems there may be dozens of AutoLogger traces pre-enabled, and if any of them are configured for high-traffic logging, that itself could contribute to resource contention and system slowness.

The Windows Performance Recorder (WPR) is able to simplify setting up an AutoLogger session by automatically configuring the Windows Registry.

[The WPR parameters](https://devblogs.microsoft.com/performance-diagnostics/setting-up-an-autologger-with-wpr/) for this setup are essentially the same as the immediate [-Start / -Stop / -Cancel commands](https://devblogs.microsoft.com/performance-diagnostics/wpr-start-and-stop-commands/), with the following translations:

- The first switch is: `-BootTrace`
- Replace -Start with: `-AddBoot`
- Replace -Stop with: &nbsp; `-StopBoot`
- Replace -Cancel with: `-CancelBoot`

In the simplest case:<br/>
 > `WPR -BootTrace -AddBoot <path>\<WPR Profile>.wprp!<Profile Name>`<br/>
 > _Restart the OS._<br/>
 > `WPR -BootTrace -StopBoot <path>\<New Trace File>.etl`<br/>
 > _OR to cancel_: `WPR -BootTrace -CancelBoot`<br/>
 > _Then use the [Windows Performance Analyzer (WPA)](https://apps.microsoft.com/detail/9n0w1b2bxgnz) to view the trace log:_<br/>
 > `WPA <path>\<New Trace File>.etl`

> [!Caution]
> After running WPR with the -AddBoot command, **DO NOT FORGET** to eventually run with -StopBoot to capture the trace and delete the AutoLogger session (or run with -CancelBoot at any time).
> Failing to do so might have a substantial impact on the system, particularly if the AutoLogger is tracing in [file mode](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpr-command-line-options#:~:text=file%20mode.), which could create a log file of unbounded size on the disk.

<a name="WPR_Profile" />

### Choosing What to Trace: The WPR Profile ###

WPR's -Start and -AddBoot commands require a [Windows Performance Recording Profile](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/introduction-to-wpr#recording-profiles) (WPRP).<br/>
Here are three options:
1. Recording Profiles provided by MSO-Scripts:
   - Specially crafted WPR Profiles are found in MSO-Scripts' WPRP folder, eg: _MSO-Scripts_\\`WPRP\CPU.wprp`
   - You can use -Verbose to see how MSO-Scripts invokes the WPRP Recording Profiles via `WPR -Start ...` and `WPR -Stop ...`<br/>
     _MSO-Scripts_\\`TraceCPU Start -Lean -Verbose`<br/>
     _MSO-Scripts_\\`TraceCPU Stop -Verbose`<br/>
     Then to set up a corresponding BootTrace, run WPR with -BootTrace and -AddBoot, -StopBoot as translated above.<br/>
     Example: `wpr.exe -Start "C:\MSO-Scripts\WPRP\CPU.wprp!CPU-SampleOnly"`<br/>
     Becomes: `wpr.exe -BootTrace -AddBoot "C:\MSO-Scripts\WPRP\CPU.wprp!CPU-SampleOnly"`
   - See the available profiles within a WPRP: `WPR -profiles .\WPRP\CPU.wprp`
   - See the details of a profile within a WPRP: `WPR -profiledetails .\WPRP\CPU.wprp!CPU-SampleOnly`

2. Recording Profiles [built into WPR](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/built-in-recording-profiles):
   - See the list of available built-in Recording Profiles: `WPR -Profiles`
   - Many recording profiles have Light and Verbose versions (Verbose is default). Optionally append: .Light or .Verbose
   - See the content of a built-in Recording Profile (ex. FileIO.Light): `WPR -ProfileDetails FileIO.Light`
   - See the aggregated content of several Recording Profiles: `WPR -ProfileDetails CPU.Verbose + FileIO.Verbose`
   - Start tracing immediately ([Memory Mode](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/built-in-recording-profiles)): `WPR -Start CPU.Light -Start FileIO.Light`
   - Trace the next Windows Restart ([File Mode](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/built-in-recording-profiles)): `WPR -BootTrace -AddBoot CPU.Light -AddBoot FileIO.Light -FileMode`
   - See: [Profiles: Built-in and Custom](https://devblogs.microsoft.com/performance-diagnostics/wpr-start-and-stop-commands/#:~:text=Profiles%20:%20Built%2Din%20and%20Custom)

3. Advanced: Create your own Windows Performance Recording Profile:
   - See: Authoring Custom Profiles [Part 1](https://devblogs.microsoft.com/performance-diagnostics/authoring-custom-profiles-part-1/), [Part 2](https://devblogs.microsoft.com/performance-diagnostics/authoring-custom-profiles-part-2/), [Part 3](https://devblogs.microsoft.com/performance-diagnostics/authoring-custom-profile-part3/); and [Authoring Recording Profiles](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/authoring-recording-profiles)
   - See also: [Customize Tracing](Customize-Tracing)

### Multiple, Simultaneous Boot Traces ###

WPR is able to set up and process multiple, simultaneous boot traces using the -InstanceName switch:

> \# Set the current directory to the root of the MSO-Scripts installation.<br/>
> `cd `_MSO-Scripts_
> 
> \# Configure the Windows Autologger to trace CPU with CLR/C#/Managed Code support via ETW at OS Restart.<br/>
> `wpr.exe -BootTrace -AddBoot ".\WPRP\CPU.wprp!CPU-SampleOnly" -AddBoot ".\WPRP\CLR.wprp!CLR" -InstanceName Trace_CPU`
>
> \# Configure the Windows Autologger to trace Network activity via ETW in [File Mode](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/logging-mode) at OS Restart.<br/>
> `wpr.exe -BootTrace -AddBoot ".\WPRP\Network.15002.wprp!NetworkMain" -FileMode -InstanceName Trace_Network`
>
> \# Restart Windows immediately.<br/>
> `shutdown -r -t 0`
> 
> Back in the Administrator command window...
> 
> \# End tracing, and capture the separate ETW Logs.<br/>
> `wpr.exe -BootTrace -StopBoot "c:\PerfLogs\Trace-CPU.etl" -InstanceName Trace_CPU`<br/>
> `wpr.exe -BootTrace -StopBoot "c:\PerfLogs\Trace-Network.etl" -InstanceName Trace_Network`
>
> \# Use MSO-Scripts to configure and launch WPA to view the CPU activity.<br/>
> _MSO-Scripts_\\`TraceCPU View -Path "c:\PerfLogs\Trace-CPU.etl"`<br/>
>
> \# Use MSO-Scripts to configure and launch WPA to view the Network activity.<br/>
> _MSO-Scripts_\\`BETA\TraceNetwork View -Path "c:\PerfLogs\Trace-Network.etl"`

> [!TIP]
> Similarly created .ETL trace files can be merged into one with this command:<br/>
> `XPerf -merge <1st file>.etl <2nd file>.etl [<3rd file>.etl] <merged file>.etl`<br/>
> For example:<br/>
> `XPerf -merge "c:\PerfLogs\Trace-CPU.etl" "c:\PerfLogs\Trace-Network.etl" "c:\PerfLogs\Merged-CPU-Network.etl"`
>
> _XPerf.exe is usually adjacent to [WPA](https://apps.microsoft.com/detail/9n0w1b2bxgnz), or it's in the [ADK](https://aka.ms/adk)'s Windows Performance Toolkit._