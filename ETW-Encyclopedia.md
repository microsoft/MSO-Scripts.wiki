The [MSO-Scripts script-set](https://github.com/microsoft/MSO-Scripts) aims to provide simple command-line tools which harness the power of
[Event Tracing for Windows](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/event-tracing-for-windows--etw-) (ETW) without requiring deep technical knowledge. Yet, for completeness, we present here an annotated collection of the many tools and techniques for making use of ETW.

## ETW Tracing Controllers ##
- **Windows Performance Recorder** (WPR - command line):

- **Windows Performance Recorder UI** (WPRUI - user interface):

- **XPerf.exe:** Usually adjacent to [WPA](https://apps.microsoft.com/detail/9n0w1b2bxgnz), or it's in the [Windows Performance Toolkit](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/).

- **PowerShell** (v5.1+): [Event Tracing Management](https://learn.microsoft.com/en-us/powershell/module/eventtracingmanagement/)

- **TraceView**: [Configures](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/traceview) and controls [trace sessions](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/trace-session).

- **TraceLog:** [an event tracing controller](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/tracelog)

- **LogMan**: [Performance Monitor on the command line](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/logman)

- **XBootMgr** (_deprecated_): [On/Off Transition Trace Capture tool](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/xperf/reference) in the [Windows Performance Toolkit](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/)

See Also:
- [Tools for Software Tracing](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/tools-for-software-tracing)
- [Choosing among VS Profiler, Windows Performance Toolkit, and PerfView](https://learn.microsoft.com/en-us/windows/apps/performance/choose-between-tools)

## ETW Trace Log Viewers ##
- **Windows Performance Analyzer** (WPA):
- **PerfView**:
- **Event Viewer**:
- **TraceView**: [Displays formatted trace messages](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/traceview) from real-time [trace sessions](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/trace-session) and [trace logs](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/trace-log).
- Message Analyzer (_Deprecated_): [Open a wide variety of log file types.](https://learn.microsoft.com/en-us/shows/taste-of-premier/messageanalyzer)
- XPerfView (_Obsolete_)

## Windows Tracing Mechanisms ##
- [Manifested ETW](https://learn.microsoft.com/en-us/windows/win32/wes/writing-an-instrumentation-manifest)
- [TraceLogging](https://learn.microsoft.com/en-us/windows/win32/tracelogging/trace-logging-portal)
- [Classic/MOF](https://learn.microsoft.com/en-us/windows/win32/etw/event-tracing-mof-classes)
- [Windows Trace PreProcessor](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/wpp-software-tracing) (WPP)
- [Windows Management Infrastructure (WMI) Event Tracing](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/wmi-event-tracing)

See also: 
- [Writing Events](https://learn.microsoft.com/en-us/windows/win32/etw/writing-events)
- [About Event Tracing - Providers](https://learn.microsoft.com/en-us/windows/win32/etw/about-event-tracing#providers)

## List Registered ETW Providers ##
- **Windows Performance Recorder:** `WPR -Providers`
- **XPerf:** `XPerf -Providers I`
- **LogMan:** `LogMan Providers`
- **WEvtUtil:** `WEvtUtil EP`
- **PowerShell:** `Get-NetEventProvider -ShowInstalled | Select-Object -Property Name,Guid`
- **RegEdit:** `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\WINEVT\Publishers`

## Detail a Particular ETW Provider ##
- **LogMan:** `LogMan Query Providers <Provider Name>`
- **WEvtUtil:** `WEvtUtil GP <Provider Name>`
- **PowerShell:** `Get-NetEventProvider -ShowInstalled <Provider Name> | Select-Object -Property *`

## List Running ETW Logging Sessions ##
_Administrator Privilege Required:_
- LogMan:<br/>
&nbsp; &nbsp; `logman -ets query | findstr WPR`
- User Interface:<br/>
&nbsp; &nbsp; Run: PerfMon.msc<br/>
&nbsp; &nbsp; Data Collector Sets > Event Trace Sessions > _dbl-click a session_
- PowerShell (v5.1+):<br/>
&nbsp; &nbsp; `Get-ETWTraceSession -Name *`
- XPerf:<br/>
&nbsp; &nbsp; `xperf -Loggers | findstr -v Flags`<br/>
&nbsp; &nbsp; `xperf -LoggersWithNames`

## Detail a Particular ETW Logging Session ##
- LogMan:<br/>
&nbsp; &nbsp; `logman -ets query "<Session Name>"`<br/>
- PowerShell (v5.1+):<br/>
&nbsp; &nbsp; `Get-ETWTraceSession -Name "<Session Name>"`
- XPerf:<br/>
&nbsp; &nbsp; `xperf -LoggersWithNames "<Session Name>"`

## List AutoLogger Entries ##
- PowerShell (v5.1+):<br/>
&nbsp; &nbsp; `Get-AutoLoggerConfig`
- RegEdit:<br/>
&nbsp; &nbsp; `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\WMI\Autologger`

## Detail a Particular AutoLogger Entry ##
- PowerShell (v5.1+):<br/>
&nbsp; &nbsp; `Get-AutoLoggerConfig "<Session Name>"`

## Create a Custom Windows Recording Profile (.WPRP file) ##
- Create a Recording Profile from scratch.
  - [Authoring Recording Profiles](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/authoring-recording-profiles)
  - Authoring Custom Profiles: [Part 1](https://devblogs.microsoft.com/performance-diagnostics/authoring-custom-profiles-part-1/) &amp; [Part 2](https://devblogs.microsoft.com/performance-diagnostics/authoring-custom-profiles-part-2/)

- Modify one of the MSO-Scripts Recording Profiles, found at:<br/>
  &nbsp; &nbsp; _MSO-Scripts_\\`WPRP\`<br/>
  &nbsp; &nbsp; _MSO-Scripts_\\`BETA\WPRP\`

- Let MSO-Scripts create a [custom Recording Profile](https://github.com/microsoft/MSO-Scripts/wiki/Customize-Tracing#envvar) (_in PowerShell syntax_):<br/>
  &nbsp; &nbsp; `$Env:WPT_XPERF="Microsoft-Windows-TCPIP + e53c6823-7bb8-44bb-90dc-3f86090d48a6:0x00A4:4:Stack"`<br/>
  &nbsp; &nbsp; _MSO-Scripts_\\`TraceCPU Start -Lean -Loop -Verbose`<br/>
  &nbsp; &nbsp; _MSO-Scripts_\\`TraceCPU Cancel`<br/>
  &nbsp; &nbsp; _Find the custom Recording Profile at:_ `$Env:LocalAppData\MSO-Scripts\WPR_XPERF_Profile.wprp`

- Export (and modify) a Recording Profile [built into WPR](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/built-in-recording-profiles) with: [-ExportProfile](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpr-command-line-options#exportprofile)<br/>
  &nbsp; &nbsp; `WPR -Profiles`<br/>
  &nbsp; &nbsp; `WPR -ExportProfile CPU.Verbose <path>\MyCPU.wprp -FileMode`
