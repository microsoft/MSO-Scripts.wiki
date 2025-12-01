Event Tracing for Windows (ETW) can collect data from any of _thousands_ of different 'providers' originating from:
* Certain Applications (Office, Edge, Chrome, ...)
* Windows
* The CPU itself

MSO-Scripts enables specific ETW providers to analyze the behavior and resource usage of Windows Applications.

You can easily customize this in a variety of ways.

<a name="providers"/>

## ETW Providers ##
**Q.** How do I even know which ETW Providers (data sources) are available?<br/>
**A.** ETW has these classes of data providers:
* [System Provider](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/2-system-and-event-provider-definitions#system-providers)
* [Event Provider](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/2-system-and-event-provider-definitions#event-providers)
* [Heap Event Provider](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/2-system-and-event-provider-definitions#heap-event-providers)
* [Hardware Counter](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/recording-pmu-events)

Available **System Providers** are [listed here](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/keyword-%2Din-systemprovider%2D#remarks), and their corresponding [stackwalk options](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/stack-wpa#remarks).

Each of these commands creates a list of **Event Providers** registered on the current system:
* `WPR -providers`
* `XPerf -providers I`<br/>
_XPerf.exe is often adjacent to WPA.exe, or part of the [ADK](https://aka.ms/ADK)._
* `LogMan query providers`<br/>
_Details of a specific ETW provider:_ `LogMan query providers <Name of Provider>`
* `wevtutil ep`<br/>
_Details of a specific ETW provider:_ `wevtutil gp <Name of Provider>`
* PowerShell: `Get-NetEventProvider -ShowInstalled | Format-Table -Property Name,GUID`

> [!Note]
> Certain applications make available many additional ETW **Event Providers** by way of [TraceLogging](https://learn.microsoft.com/en-us/windows/win32/tracelogging/trace-logging-portal).
> These are discovered via documentation.  See: [Windows Tracing Mechanisms](ETW-Encyclopedia#tracing_mechanisms)

<a name="envvar"/>

## Environment Variables ##
MSO-Scripts can enable extra ETW providers (without modifying the scripts) by way of two environment variables:

#### **<u>WPT_XPERF</u>** = _a list of ETW Event Provider definitions in ['XPerf -on' format](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/start#parameters), separated by '+'_

Format: `Name|GUID : KeywordFlags : Level : Stack` (_with additional definitions separated by '+'_)
* Name|GUID: &nbsp;Name or GUID of an ETW provider (_Mandatory_)
* KeywordFlags: &nbsp;64-bit numeric value indicating which subsets of events to enable (default = all) (_Optional_)
* Level: &nbsp;Logging level (0-255): 1=Critical, 2=Error, 3=Warning, 4=Information, 5=Verbose (default) (_Optional_)
* Stack: &nbsp;If present, a call stack will be collected for each event. (_Optional_)

**Example:** `Microsoft-Windows-TCPIP + Microsoft-Windows-RPC:::Stack + e53c6823-7bb8-44bb-90dc-3f86090d48a6:0x00A4:4:Stack`<br/>
**Interpretation:** Add 3 ETW providers: TCPIP + RPC with stackwalk + Winsock-AFD, keyword 0x00A4, level 4, with stackwalk

> [!NOTE]
> MSO-Scripts uses the **WPT_XPERF** environment variable to automatically create a [WPR Recording Profile](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/recording-profiles): `WPR_XPERF_Profile.wprp`
>
> See: [Create a Custom Recording Profile](https://github.com/microsoft/MSO-Scripts/wiki/ETW-Encyclopedia#custom_profile:~:text=TraceCPU%20Start)

#### **<u>WPT_WPRP</u>** = _a list of [WPR Recording Profiles](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/recording-profiles); semicolon-separated, in any of these formats:_
* Full path with profile name: `c:\MyProfiles\MyProfile.wprp!ProfileName`<br/>
_To see a list of available Profile Names, run:_ `WPR -Profiles c:\MyProfiles\MyProfile.wprp`
* Relative path with profile name: `.\WPRP\OtherProfile.wprp!ProfileName` (_relative to the script's folder_)<br/>
or `..\WPRP\OtherProfile.wprp!ProfileName` (_relative to the root script folder_)
* The name of a Built-in Recording Profile, eg. `Registry`<br/>
_To see a list of available Built-in Recording Profiles, run:_ `WPR -Profiles`<br/>
_These Built-in Recording Profiles optionally take a suffix: .Light or .Verbose_<br/>
_To see the contents of a Recording Profile, run:_ `WPR -ProfileDetails Registry.Light`

> [!TIP]
> Every WPR Profile has a [Logging Mode](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/logging-mode): **File** and/or **Memory**.
> (MSO-Scripts defaults to **File** Logging Mode.)<br/>
> To trace in **Memory** Logging Mode (Circular Buffer), run the _Trace* Start_ script with -Loop: `TraceCPU Start -Loop ...`

> [!NOTE]
> Separate WPRP Recording Profiles can create separate event collectors, which may record duplicate copies of various events, and could max out WPR's session limit. MSO-Scripts avoids this by giving all [`<EventCollector>`](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/eventcollector#:~:text=Name) elements the same name: "MSO Event Collector"<br/>
> See: [Controlling the Event Session Name](https://devblogs.microsoft.com/performance-diagnostics/controlling-the-event-session-name-with-the-instance-name/#the-session-name-in-wpr)
>> To list the collectors in a running MSO-Scripts profiling session, use `Status -verbose`, for example:<br/>
>> &nbsp; &nbsp; `.\TraceCPU Status -verbose`<br/>
>> To list the collectors defined by a set of WPR Profiles, run WPR with `-ProfileDetails`, for example:<br/>
>> &nbsp; &nbsp; `WPR -ProfileDetails ".\WPRP\CPU.wprp!CPU-Dispatch" + ".\WPRP\FileDiskIO.wprp!FileAndDiskIO"`<br/>
>> In each case look for "Collector Name". Typically there will be a **System Collector** and an **Event Collector**, and under the System Collector there should be _at least:_ `Loader` and `ProcessThread`<br/>

See also: [Create a Custom Windows Recording Profile (.WPRP file)](ETW-Encyclopedia#custom_profile)

<a name="modify"/>

## Modify the Scripts (Advanced) ##
The MSO-Scripts' PowerShell and XML code is formatted to be relatively easy to modify:

* Add a new WPR Recording Profile (.WPRP file):<br/>
In the _Trace*_.ps1 script, find the definition of `$TraceParams.RecordingProfiles` and add a recording profile description:
  * Full path with profile name: `c:\MyProfiles\MyProfile.wprp!ProfileName`<br/>
_To see a list of available Profile Names, run:_ `WPR -Profiles c:\MyProfiles\MyProfile.wprp`
  * Relative path with profile name: `.\WPRP\OtherProfile.wprp!ProfileName` (_relative to the script's folder_)<br/>
or `..\WPRP\OtherProfile.wprp!ProfileName` (_relative to the root script folder_)
  * The name of a Built-in Recording Profile, eg. `Registry`<br/>
_To see a list of available Built-in Recording Profiles, run:_ `WPR -Profiles`

   [_See: [Authoring Custom WPR Profiles](https://devblogs.microsoft.com/performance-diagnostics/authoring-custom-profiles-part-1/)_]<br/>
   [_See the Technical Note above about event duplication when multiple Recording Profiles enable the same providers._]

* Modify an existing WPR Recording Profile (WPRP\\*.wprp file):
  * Find and add to the `<EventProvider>` and `<EventProviderId>` records.
  * Find and add to the `<SystemProvider>` and `<SystemProviderId>` records.

  See: [System and Event Provider Definitions](https://docs.microsoft.com/en-us/windows-hardware/test/wpt/2-system-and-event-provider-definitions) and [ETW Providers](#providers) (above)

<a name="pmu"/>

## CPU Monitor Counters (Advanced) ##
Modern CPUs have many internal event counters, which ETW is able to expose.<br/>
These event counters include: [Instructions Retired](https://www.intel.com/content/www/us/en/docs/vtune-profiler/user-guide/2025-0/instructions-retired-event.html), [Cache Misses](https://www.intel.com/content/www/us/en/docs/vtune-profiler/user-guide/2025-0/cpu-metrics-reference.html#LLC-MISS-COUNT), [Branch Mispredicts](https://www.intel.com/content/www/us/en/docs/vtune-profiler/user-guide/2025-0/cpu-metrics-reference.html#BRANCH-MISPREDICT), _and numerous others._

**<u>SHORT STORY</u>**

ETW has two mechanisms for capturing CPU event counters:
1. SAMPLING:&nbsp; Every _N_ CPU events, capture an ETW event with stackwalk.<br/>
Over time, this will generate a statistical picture of where those specific CPU events are happening.
2. GATHERING:&nbsp; Gather the various CPU counters whenever a _specific Windows Kernel event_ occurs.<br/>
That _specific Windows Kernel event_ is usually a Thread Context Switch (CSWITCH), so that the CPU counts are associated with the thread which was executing on that logical CPU.

Quick Start:
* To gather-trace Cycles per Instruction Retired (CPI), run one of:
  * _MSO-Scripts_\\`BETA\TracePMC Start -CPI`
  * _MSO-Scripts_\\`BETA\PMC.bat`
* To sample-trace Branch Mispredicts and Cache Misses, run one of:
  * _MSO-Scripts_\\`BETA\TracePMC Start -PMC *`
  * _MSO-Scripts_\\`BETA\PMCs.bat`
* To view the resulting trace, run:
  * _MSO-Scripts_\\`BETA\TracePMC View [-Path <path>\<file>.etl]`

  _WPA has special views for CPI, Branch Mispredicts, and Cache Misses._
<br/>

**<u>LONG STORY</u>**

Windows is pre-configured with a variety of CPU Counters.  Others can be added.
* To list the currently available CPU Counters, run one of:
  * `WPR -PMCSources`
  * `XPerf -PMCSources`<br/>
  _If there is only one counter listed then your machine is probably configured for HYPER-V._

Additional CPU-specific Counters can be registered via the Windows Registry.<br/>
For Intel CPUs, run:<br/>
&nbsp; &nbsp; _MSO-Scripts_\\`BETA\Generate-PmuRegFile -Description`<br/>
and follow the instructions at the end.

* To sample-trace specific CPU counters, run one of:
  * _MSO-Scripts_\\`BETA\TracePMC Start -PMC Counter1[,Counter2[,...]]`
  * _MSO-Scripts_\\`BETA\PMCs.bat Counter1 [Counter2 [...]]`
* To gather-trace specific CPU counters at each Thread Context Switch (CSWITCH) event, run:
  * _MSO-Scripts_\\`BETA\PMC.bat Counter1 [Counter2 [...]]`
* To view the resulting trace, run one of:
  * _MSO-Scripts_\\`BETA\TracePMC View [-Path <path>\<file>.etl]`
  * `WPA <path>\<file>.etl -profile` _MSO-Scripts_\\`BETA\WPAP\CPUCounters.wpaProfile`

**<u>FURTHER READING</u>**
* [Recording PMU Events](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/recording-pmu-events)
* [Recording Hardware Performance (PMU) Events with Complete Examples](https://devblogs.microsoft.com/performance-diagnostics/recording-hardware-performance-pmu-events-with-complete-examples/)
* [Intel CPU Metrics Reference](https://www.intel.com/content/www/us/en/docs/vtune-profiler/user-guide/2025-0/cpu-metrics-reference.html)

<br/>

<a name="resources"/>

**<u>WINDOWS PERFORMANCE RESOURCES</u>**
* [Windows Performance Deep Dive](https://www.youtube.com/@WindowsPerformanceDeepDive) (_Videos_)
* [Microsoft Developer Channel - Performance](https://www.youtube.com/@MicrosoftDeveloper/search?query=Performance) (_Videos_)
* [Instrument Your Code with ETW](https://learn.microsoft.com/en-us/windows-hardware/test/weg/instrumenting-your-code-with-etw)
* [Planning and Measuring Performance](https://learn.microsoft.com/en-us/windows/uwp/debug-test-perf/planning-and-measuring-performance)
* [Windows Performance Deep Dive Troubleshooting](https://www.youtube.com/watch?v=6IXx7xx8t2Y) _TechEd 2014_
* [App Performance: The Windows Performance Toolkit](https://www.youtube.com/watch?v=qfB0F7hY-Go) _Build 2013_
* [Improving Performance with the Windows Performance Toolkit](https://www.youtube.com/watch?v=nSPsrMFlqUE) _Build 2011_
* [Introduction to Windows Performance Analyzer](https://devblogs.microsoft.com/performance-diagnostics/wpa-intro/)
* [**TraceEvent** – Monitoring and Diagnostics for the Cloud](https://devblogs.microsoft.com/dotnet/announcing-traceevent-monitoring-and-diagnostics-for-the-cloud/)
* Performance Counters: Defrag Tools Videos #82/83/84 [Part 1](https://learn.microsoft.com/en-us/shows/defrag-tools/82-performance-counters-part-1) / [Part 2](https://learn.microsoft.com/en-us/shows/defrag-tools/83-performance-counters-part-2) / [Part 3](https://learn.microsoft.com/en-us/shows/defrag-tools/84-performance-counters-part-3)
