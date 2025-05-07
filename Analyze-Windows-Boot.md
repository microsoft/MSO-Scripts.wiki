### **_Why is Windows taking so long to start? What's it doing!?_** ###

The Windows AutoLogger can track virtually any type of system activity as the OS initializes and signs you in.

## <u>The Short Story</u> ##

MSO-Scripts makes it easy to analyze Windows start-up for a variety of system resources:<br/>
CPU, Memory, Network, File & Disk I/O, Handles, Registry, etc.

It uses the [Windows Performance Recorder](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/windows-performance-recorder) (WPR, built-in to Windows 10/11+), which sets up a [Windows AutoLogger session](https://learn.microsoft.com/en-us/windows/win32/etw/configuring-and-starting-an-autologger-session) to track system activity during the next OS restart and sign-in.

<a name="quickstart" />

## <u>Quick Start</u> ##

To capture system activity during Windows start-up/restart, simply add a `-Boot` switch to the MSO-Scripts' Start, Stop, Status, or Cancel command:

> - Clone, or download and unzip [MSO-Scripts](../archive/refs/heads/main.zip).<br/>
> - Open an _Administrator_ Terminal or PowerShell or CMD window.<br/>
>
> - _Configure the Windows Autologger to start an ETW trace of CPU activity during the next OS restart._<br/>
> _MSO-Scripts_\\`TraceCPU Start -Boot -Lite`
>
> - _Restart Windows immediately._<br/>
> `shutdown -r -t 0`
>
> Back in the Administrator command window...
>
> - _Stop tracing, reset the AutoLogger, and capture the ETW Log._<br/>
> _MSO-Scripts_\\`TraceCPU Stop -Boot`
>
> - _Launch the [Windows Performance Analyzer](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/windows-performance-analyzer) (WPA) to view the sources of all the CPU activity._<br/>
> _MSO-Scripts_\\`TraceCPU View`

Try it also with the other scripts: [TraceNetwork](Network-Activity), [TraceFileDiskIO](File-and-Disk-IO), etc.

> [!IMPORTANT]
> If the PowerShell script does not run, you can instead run the Batch script: _MSO-Scripts_\\`TraceCPU.BAT ...`<br/>
> See: [What if I can't run PowerShell scripts in my environment?](Frequently-Asked-Questions#policy)

<br/>

<a name="longstory" />

## <U>The Long Story</u> ##

Early in the Windows start-up sequence, [the Windows AutoLogger system](https://learn.microsoft.com/en-us/windows/win32/etw/configuring-and-starting-an-autologger-session) enumerates the subkeys the [Windows Registry](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry) key:<br/>
`HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\WMI\Autologger\...`<br/>
For each subkey which contains the value Start=1, the AutoLogger reads its configuration and enables the defined ETW tracing.

> [!NOTE]
> On some systems there may be dozens of AutoLogger traces pre-enabled, and if any of them are configured for high-traffic ETW logging, that itself could contribute to resource contention and system slowness.

The Windows Performance Recorder (WPR) is able to simplify [setting up an AutoLogger session](https://devblogs.microsoft.com/performance-diagnostics/setting-up-an-autologger-with-wpr/) by automatically configuring the Windows Registry.

MSO-Scripts uses WPR and the AutoLogger to easily capture an ETW trace during Windows start-up, and simplifies viewing it in the Windows Performance Analyzer.

<a name="examples" />

#### Some Additional Examples ####

Log and view the [**Network**](Network-Activity) activity that happens during Windows restart.
```
BETA\TraceNetwork Start -Boot
ShutDown -r -t 0
BETA\TraceNetwork Stop -Boot
BETA\TraceNetwork View
```
Log and view the [**File and Disk I/O**](File-and-Disk-IO) activity that happens during Windows restart.
```
TraceFileDiskIO Start -Boot
ShutDown -r -t 0
TraceFileDiskIO Stop -Boot
TraceFileDiskIO View
```
Log and view the [**Windows Heap**](Windows-Heap) activity of _SomeStartupApp.exe_, which launches automatically during Windows restart.
```
TraceHeap Start -Boot -EXE SomeStartupApp.exe
ShutDown -r -t 0
TraceHeap Stop -Boot
TraceHeap View
```
You can further customize what ETW data providers MSO-Scripts enables. See: [Customize Tracing](Customize-Tracing)

> [!Caution]
> After running `TraceCPU Start -Boot ...`, **DO NOT FORGET** to eventually run `TraceCPU Stop -Boot` to capture the trace and delete the AutoLogger session, or run `TraceCPU Cancel -Boot` at any time.<br/>
> Failing to do so might have a **substantial impact** on the system, particularly if the AutoLogger is tracing in [file mode](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpr-command-line-options#:~:text=file%20mode.) (TraceCPU's default mode), which could create a log file of **unbounded size** on the disk.
> Likewise for the other Trace* scripts, or if you are using [the raw WPR commands](https://devblogs.microsoft.com/performance-diagnostics/setting-up-an-autologger-with-wpr/): `-BootTrace, -AddBoot, -StopBoot, -CancelBoot`
>
> To programmatically list the current AutoLogger entries (noting those where Start=1), use PowerShell: `Get-AutoLoggerConfig`

> [!TIP]
> Get a list of currently running ETW logging sessions (created via WPR) using this command (with Administrator privilege):<br/>
> &nbsp; `logman -ets query | findstr WPR`<br/>
> List the technical details of a particular ETW logging session:<br/>
> &nbsp; `logman -ets query "<Name of Session>"`<br/>
> List ETW logging sessions via User Interface:<br/>
> &nbsp; &nbsp;Run: PerfMon.msc<br/>
> &nbsp; &nbsp;Data Collector Sets > Event Trace Sessions > _dbl-click a session_<br/>
> Or via [PowerShell](https://learn.microsoft.com/en-us/powershell/module/eventtracingmanagement/) (v5.1+):<br/>
> &nbsp; `Get-ETWTraceSession -Name *`<br/>
> For additional detail, run with Admin privilege:<br/>
> &nbsp; `xperf -Loggers | findstr -v Flags`<br/>
> &nbsp; `xperf -LoggersWithNames`
>
> _XPerf.exe is usually adjacent to [WPA](https://apps.microsoft.com/detail/9n0w1b2bxgnz), or it's in the [ADK](https://aka.ms/adk)'s Windows Performance Toolkit._

<br/>

<a name="chart" />

### Windows Startup Sequence Chart ###
When a Windows Startup trace is started using the -Boot switch, it captures events necessary to chart the startup sequence.

From within the Windows Performance Analyzer (WPA):
- Profiles > Apply > Browse Catalog > FullBoot.Boot.wpaProfile > Open
- Select the "Deep Analysis" tab and the expand the top chart: "Regions of Interest - FullBoot"

<img width="900" alt="Windows Boot Chart" src="https://github.com/user-attachments/assets/af76ec50-1263-45b8-9ec4-9d7d1b51ac02" /><br/>
**Windows Startup Sequence Chart**

**How It Works**
- MSO-Scripts captures an extra set of ETW Providers via:&nbsp; _MSO-Scripts_\\WPRP\WindowsProviders.wprp!WindowsStartup
- WPR loads the WPA View Profile:&nbsp; .\CustomDataSources\Event_Tracing_for_Windows\Catalog\FullBoot.Boot.wpaProfile
- The WPA View Profile references a [Regions of Interest](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/regions-of-interest) file:&nbsp; FullBoot.Boot.Regions.xml

<br/>

<a name="simultaneous" />

### Multiple Simultaneous Traces ###

MSO-Scripts is able to capture multiple traces simultaneously.<br/>
For example, to capture and view traces of both [CPU](CPU-and-Threads) and [Network](Network-Activity) activity _during Windows restart:_

```
.\TraceCPU Start -Boot -Lite
BETA\TraceNetwork Start -Boot

shutdown -r -t 0

.\TraceCPU Stop -Boot
BETA\TraceNetwork Stop -Boot

.\TraceCPU View
BETA\TraceNetwork View
```

The traces are kept separate using WPR's [-InstanceName option](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpr-command-line-options#:~:text=Instancename%20option).

> [!TIP]
> Similarly created ETW Trace Log (.ETL) files can be merged into one with this command:<br/>
> &nbsp; `WPR -merge <1st file>.etl <2nd file>.etl [<3rd file>.etl] <merged file>.etl -compress`<br/>
> For example:<br/>
> &nbsp; `WPR -merge "c:\PerfLogs\Trace-CPU.etl" "c:\PerfLogs\Trace-Network.etl" "c:\PerfLogs\Merged-CPU-Network.etl" -compress`
>
> See: [WPR -Merge ...](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpr-command-line-options#merge)

<br/>

<a name="services" />

### Analyzing System Services ###

Many [Windows System Services](https://learn.microsoft.com/en-us/dotnet/framework/windows-services/introduction-to-windows-service-applications) launch during System start-up/restart. Most of them run within instances of the same executable: **SvcHost.exe**<br/>
There are two ways that the Windows Performance Analyzer (WPA) is able to expose the system services associated with each process (usually SvcHost.exe):<br/>

1. Many WPA data tables make available the column: "Display Name" or "Service Display Name".  The _Display Name_ is the full name of the system service.<br/>
You can use the [WPA View Editor](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/view-editor) to set the first three columns to this convenient arrangement:<br/>
| &nbsp; Process Name &nbsp; | &nbsp; **_Service_ Display Name** &nbsp; | &nbsp; Process &nbsp; | &nbsp; ...<br/>
<br/>

> <img alt="View Editor - Display Name" src="https://github.com/user-attachments/assets/9fc5a1b1-276f-4773-9e46-7f6279b00a18" width="500" /><br/>
> **View Editor - Display Name**<br/>
> <br/>
>
> <img alt="System Service Display Name" src="https://github.com/user-attachments/assets/7d363503-597d-440f-a334-eaa70ffb6364" width="500" /><br/>
> **Data Table - System Service Display Name**
<br/>

2. If the WPA data table does not provide a _[Service] Display Name_ column, then you can look up the service name by Process ID.<br/>
- In WPA: Trace > System Configuration<br/>
- Select: "Services" (in the left column of the "System Configuration" tab)<br/>
- Move the "Process" column header to be the first column of the table, and sort by that column.<br/>
- Look up the _Process Name_ (_Process ID_) to find the corresponding "Display Name" & "Service Name" in the same row.<br/>

> <img width="700" alt="Process To Service Table" src="https://github.com/user-attachments/assets/a9163b4f-dfae-41e3-9ae5-7c8821f4eccd" /><br/>
> **Table of System Services grouped by Running Process**

<br/>

<a name="shutdown" />

## <u>Analyze System Shutdown</u> ##

Here are three ways to capture a trace during Windows Shutdown:

1. Use MSO-Scripts with any Trace script:<br/>
   a. Within a CMD/PowerShell/Terminal (Administrator) window:<br/>
   Set the environment variable **WPT_Mode:** `set WPT_Mode=Shutdown` OR `$Env:WPT_Mode=Shutdown`<br/>
   b. Run (for example): `TraceCPU Start -Lite`<br/>
   _It should report: "WPT_Mode: Able to trace System Shutdown."_<br/>
   c. Restart Windows manually, or run: `Shutdown -r -t 0`<br/>
   _Back in a CMD/PowerShell/Terminal (Admin) window:_<br/>
   d. Run: `TraceCPU Stop`<br/>
   e. View the final trace: `TraceCPU View`<br/>
   <br/>
2. OR: Use WPR directly:<br/>
   a. Run in a CMD/PowerShell/Terminal (Administrator) window:<br/>
   &nbsp; &nbsp; `WPR -Start <WPR_Profile>.wprp!<Profile> -Shutdown -FileMode -RecordTempTo <TempPath> -InstanceName Shutdown`<br/>
   b. Restart Windows manually, or run: `Shutdown -r -t 0`<br/>
   c. Back in a CMD/PowerShell/Terminal (Admin) window, Run:<br/>
   &nbsp; &nbsp; `WPR -Stop "<TracePath>\Shutdown.etl" -InstanceName Shutdown`<br/>
   d. View the final trace:<br/>
   &nbsp; &nbsp; `WPA "<TracePath>\Shutdown.etl"`<br/>
   <br/>
3. OR: Run [WPRUI](https://devblogs.microsoft.com/performance-diagnostics/wpr-intro/#:~:text=Installation) > More Options > Choose: Performance Scenario = Shutdown (1 iteration), and follow the directions.<br/>
<br/>

> [!NOTE]
> - Initiate the Shutdown trace in [File mode, not Memory mode](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/logging-mode) (_MSO-Scripts: No -LOOP switch_).<br/>
> - When ETW tracing starts, one or more (usually two) .ETL collector files are created in the "-RecordTempTo" folder.<br/>
> - When Windows shuts down, tracing stops and those collector files are closed automatically.<br/>
> - For a Shutdown trace, the Stop command (WPR: -Stop) remembers and reopens the collector files and merges them into a final .ETL trace.<br/>
<br/>

### Windows Shutdown Sequence Chart ###
When a Windows Shutdown trace is started using WPT_Mode=Shutdown, it captures events necessary to chart the shutdown sequence.

From within the Windows Performance Analyzer (WPA):
- Profiles > Apply > Browse Catalog > FullBoot.Shutdown.wpaProfile > Open
- Select the "Deep Analysis" tab and the expand the top chart: "Regions of Interest - FullBoot" [sic]

<img width="819" alt="WindowsShutdownChart" src="https://github.com/user-attachments/assets/10592356-2a01-4c56-8869-f41b42634835" /><br/>
**Windows Shutdown Sequence Chart**

**How It Works**
- MSO-Scripts captures an extra set of ETW Providers via:&nbsp; _MSO-Scripts_\\WPRP\WindowsProviders.wprp!WindowsShutdown
- WPR loads the WPA View Profile:&nbsp; .\CustomDataSources\Event_Tracing_for_Windows\Catalog\FullBoot.Shutdown.wpaProfile
- The WPA View Profile references a [Regions of Interest](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/regions-of-interest) file:&nbsp; FullBoot.Shutdown.Regions.xml

<br/>

<!--
Capture a trace from Windows Startup through Shutdown:<br/>
   a. Run (for example): `TraceCPU Start -Boot -Lite`<br/>
   b. Restart Windows manually to trace the next Startup, or run: `Shutdown -r -t 0`<br/>
   _Exercise your Windows scenarios._<br/>
   You must now disable the Windows Autologger for this trace without actually stopping the trace, else it will overwrite the intermediate tracing files:<br/>
   PowerShell: `GCI "HKLM:\SYSTEM\CurrentControlSet\Control\WMI\Autologger" | ? { $_.PSChildName.StartsWith('WPR_initiated_MSO-Trace-') } | SP -Name 'Start' -Value 0`<br/>
   c. Again restart Windows manually to trace Shutdown, or run: `Shutdown -r -t 0`<br/>
   _Back in a CMD/PowerShell/Terminal (Admin) window:_<br/>
   d. Merge the _abandoned_ WPR-initiated trace collector files:<br/>
   `wpr -merge "$Env:LOCALAPPDATA\MSO-Scripts\WPR_initiated_MSO-Trace-CPU.Boot_boottr_MSO Event Collector.etl"`<br/>
    `"$Env:LOCALAPPDATA\MSO-Scripts\WPR_initiated_MSO-Trace-CPU.Boot_boottr_WPR System Collector.etl"`<br/>
    `"$Env:TEMP\FullSession.etl"`
   e. View the final trace: `TraceCPU View -Path "$Env:TEMP\FullSession.etl" -FastSym`<br/>
<br/>
-->

<a name="more" />

## <u>More to Explore<u> ##
- [Expose Windows Startup Slowness](https://youtu.be/aRBE_GFMImk) (_Video_)
- [Setting Up an AutoLogger with WPR](https://devblogs.microsoft.com/performance-diagnostics/setting-up-an-autologger-with-wpr/)
- [Configuring and Starting an AutoLogger Session](https://learn.microsoft.com/en-us/windows/win32/etw/configuring-and-starting-an-autologger-session)
- [Track Driver Footprint and Dynamic Allocations During Boot](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/memory-footprint-optimization-exercise-3)
- [Why do Computers get Slower with Age? Top 5 fixes YOU can do!](https://www.youtube.com/watch?v=Bwh6cVJHKSo) (_Video_)
