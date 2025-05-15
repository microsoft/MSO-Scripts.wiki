The [MSO-Scripts script-set](https://github.com/microsoft/MSO-Scripts) aims to provide simple command-line tools which harness the power of
[Event Tracing for Windows](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/event-tracing-for-windows--etw-) (ETW) without requiring deep technical knowledge. Yet, for completeness, we present here an annotated collection of the many tools and techniques for making use of ETW.

<a name="tracing_mechanisms" />

## Windows Tracing Mechanisms ##
- [**Classic/MOF**](https://learn.microsoft.com/en-us/windows/win32/etw/event-tracing-mof-classes): Binary format for logging Kernel events.
- [**Manifested ETW**](https://learn.microsoft.com/en-us/windows/win32/wes/writing-an-instrumentation-manifest): Extensible logging format described by a manifest from a module resource and registered with the system.
- [**TraceLogging**](https://learn.microsoft.com/en-us/windows/win32/tracelogging/trace-logging-portal): Extensible, self-describing logging format.
- [**Windows Trace PreProcessor**](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/wpp-software-tracing) (WPP): Unformatted binary data in a log file, converted to human-readable form by a postprocessor, and mainly intended for debugging code during development.
- [**Windows Management Infrastructure** (WMI) Event Tracing](https://learn.microsoft.com/en-us/windows/win32/wmisdk/tracing-wmi-activity): ETW-based replacement for WMI log files.

See also: 
- [Instrumenting Your Code with ETW](https://learn.microsoft.com/en-us/windows-hardware/test/weg/instrumenting-your-code-with-etw)
- [About Event Tracing - Providers](https://learn.microsoft.com/en-us/windows/win32/etw/about-event-tracing#providers)

<a name="controllers" />

## ETW Tracing Controllers ##
- **Windows Performance Recorder** (WPR): [a command line tool](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/windows-performance-recorder) built into Windows 10/11+
- **Windows Performance Recorder UI** (WPRUI): [a User Interface version](https://devblogs.microsoft.com/performance-diagnostics/wpr-intro/#:~:text=Installation) of WPR
- **XPerf.exe:** [an older command-line tool](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/xperf/detailed-walkthrough), usually adjacent to [WPA](https://apps.microsoft.com/detail/9n0w1b2bxgnz), or it's in the [Windows Performance Toolkit](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/).
- **PerfView**: [an open-source tool](https://aka.ms/PerfView) for collecting and viewing both time and memory performance data.
- **PowerShell** (v5.1+): [Event Tracing Management](https://learn.microsoft.com/en-us/powershell/module/eventtracingmanagement/)
- **TraceView**: [configures](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/traceview) and controls [trace sessions](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/trace-session).
- **TraceLog:** [an event tracing controller](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/tracelog)
- **LogMan**: [Performance Monitor - on the command line](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/logman)
- **XBootMgr** (_deprecated_): [On/Off Transition Trace Capture tool](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/xperf/reference) in the [Windows Performance Toolkit](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/)

See Also:
- [Tools for Software Tracing](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/tools-for-software-tracing)
- [Choosing among VS Profiler, Windows Performance Toolkit, and PerfView](https://learn.microsoft.com/en-us/windows/apps/performance/choose-between-tools)

<a name="viewers" />

## ETW Trace Log Viewers ##
- **Windows Performance Analyzer** (WPA): [the modern tool](https://devblogs.microsoft.com/performance-diagnostics/wpa-intro/) for analyzing ETW traces via charts and pivotable data tables.
- **PerfView**: [an open-source tool](https://aka.ms/PerfView) for collecting and viewing both time and memory performance data.
- **Event Viewer**: [Translates WMI events](https://learn.microsoft.com/en-us/windows/win32/wmisdk/tracing-wmi-activity#obtaining-wmi-events-through-event-viewer) to readable format.
- **TraceView**: [Displays formatted trace messages](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/traceview) from real-time [trace sessions](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/trace-session) and [trace logs](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/trace-log).
- Message Analyzer (_Deprecated_): [Open a wide variety of log file types.](https://learn.microsoft.com/en-us/shows/taste-of-premier/messageanalyzer)
- XPerfView (_Obsolete_)

See also: [Describe Windows Server Event Logs](https://learn.microsoft.com/en-us/training/modules/manage-monitor-event-logs/2-describe-windows-server-event-logs)

<a name="list_providers" />

## List Registered ETW Providers ##
- **Windows Performance Recorder:**<br/>
  `WPR -Providers`
- **XPerf:**<br/>
  `XPerf -Providers I`
- **LogMan:**<br/>
  `LogMan Providers`
- **WEvtUtil:**<br/>
  `WEvtUtil EP`
- **PowerShell:**<br/>
  `Get-NetEventProvider -ShowInstalled | Select-Object -Property Name,Guid`
- **RegEdit:**<br/>
  `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\WINEVT\Publishers`

<a name="detail_providers" />

## Detail a Particular ETW Provider ##
- **LogMan:**<br/>
  `LogMan Providers <Provider Name>`
- **WEvtUtil:**<br/>
  `WEvtUtil GP <Provider Name>`
- **PowerShell:**<br/>
  `Get-NetEventProvider -ShowInstalled <Provider Name> | Select-Object -Property *`

<a name="list_sessions" />

## List Running ETW Logging Sessions† ##
- User Interface:<br/>
  Run: PerfMon.msc<br/>
  Data Collector Sets > Event Trace Sessions > _dbl-click a session_
- LogMan:<br/>
  `logman -ets query`<br/>
  `logman -ets query | findstr WPR`
- PowerShell (v5.1+):<br/>
  `Get-ETWTraceSession -Name *`
- XPerf:<br/>
  `xperf -Loggers | findstr -v Flags`<br/>
  `xperf -LoggersWithNames`

† _Administrator Privilege Required_

<a name="detail_sessions" />

## Detail a Particular ETW Logging Session† ##
- User Interace:<br/>
  PerfMon (_above_) gives the most detailed info on ETW Logging Sessions.
- LogMan:<br/>
  `logman -ets query "<Session Name>"`<br/>
- PowerShell (v5.1+):<br/>
  `Get-ETWTraceSession -Name "<Session Name>" | Select-Object -Property *`
- XPerf:<br/>
  `xperf -LoggersWithNames "<Session Name>"`

<a name="list_autologgers" />

## List [AutoLogger](https://learn.microsoft.com/en-us/windows/win32/etw/configuring-and-starting-an-autologger-session) Entries† ##
- User Interface:<br/>
  Run: PerfMon.msc<br/>
  Data Collector Sets > Startup Event Trace Sessions > _dbl-click a session_
- PowerShell (v5.1+):<br/>
  `Get-AutoLoggerConfig`
- RegEdit:<br/>
  `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\WMI\Autologger`

_AutoLogger entries are disabled when: Start=0_

<a name="detail_autologgers" />

## Detail a Particular AutoLogger Entry† ##
- User Interace:<br/>
  PerfMon (_above_) gives the most detailed info on AutoLogger entries.
- PowerShell (v5.1+):<br/>
  `Get-AutoLoggerConfig "<Config Name>" | Select-Object -Property *`

<a name="enable_autologgers" />

## Enable/Disable a Particular AutoLogger Entry† ##
- PowerShell (v5.1+):<br/>
  `Set-AutoLoggerConfig -Name "<Config Name>" -Start 1 or 0`

_The AutoLogger Start state may be regularly re/set by its originating service._

See: [Configuring and Starting an AutoLogger Session](https://learn.microsoft.com/en-us/windows/win32/etw/configuring-and-starting-an-autologger-session)

<a name="custom_profile" />

## Create a Custom Windows Recording Profile (.WPRP file) ##
- Create a Recording Profile from scratch.
  - [Authoring Recording Profiles](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/authoring-recording-profiles)
  - Authoring Custom Profiles: [Part 1](https://devblogs.microsoft.com/performance-diagnostics/authoring-custom-profiles-part-1/) &amp; [Part 2](https://devblogs.microsoft.com/performance-diagnostics/authoring-custom-profiles-part-2/)

- Modify one of the MSO-Scripts Recording Profiles, found at:<br/>
  &nbsp; &nbsp; _MSO-Scripts_\\`WPRP\`<br/>
  &nbsp; &nbsp; _MSO-Scripts_\\`BETA\WPRP\`

- Create a custom Recording Profile using ['XPerf -on' notation](Customize-Tracing#envvar) _in PowerShell_‡:<br/>
  &nbsp; &nbsp; `$Env:WPT_PATH="$Env:LocalAppData\MSO-Scripts"`<br/>
  &nbsp; &nbsp; `$Env:WPT_XPERF="Microsoft-Windows-TCPIP + e53c6823-7bb8-44bb-90dc-3f86090d48a6:0x00A4:4:Stack"`<br/>
  &nbsp; &nbsp; `cd `_MSO-Scripts\\_<br/>
  &nbsp; &nbsp; `& { . .\Include.ps1; WPRPFromProviderString $Env:WPT_XPERF }`<br/>
  &nbsp; &nbsp; _Find the custom Recording Profile ! Profile_Name at:_ `$Env:WPT_PATH\WPR_XPERF_Profile.wprp ! AUX_Profile`

- Let MSO-Scripts create a [custom Recording Profile](https://github.com/microsoft/MSO-Scripts/wiki/Customize-Tracing#envvar) (_in PowerShell syntax‡, Admin Privilege_):<br/>
  &nbsp; &nbsp; `$Env:WPT_PATH="$Env:LocalAppData\MSO-Scripts"`<br/>
  &nbsp; &nbsp; `$Env:WPT_XPERF="Microsoft-Windows-TCPIP + e53c6823-7bb8-44bb-90dc-3f86090d48a6:0x00A4:4:Stack"`<br/>
  &nbsp; &nbsp; _MSO-Scripts_\\`TraceCPU Start -Lean -Loop -Verbose`<br/>
  &nbsp; &nbsp; _MSO-Scripts_\\`TraceCPU Cancel`<br/>
  &nbsp; &nbsp; _Find the custom Recording Profile ! Profile_Name at:_ `$Env:WPT_PATH\WPR_XPERF_Profile.wprp ! AUX_Profile`

- Export (and modify) a Recording Profile [built into WPR](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/built-in-recording-profiles) with: [-ExportProfile](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpr-command-line-options#exportprofile)<br/>
  &nbsp; &nbsp; `WPR -Profiles`<br/>
  &nbsp; &nbsp; `WPR -ExportProfile CPU.Verbose <path>\MyCPU.wprp -FileMode`

See also:
- [Recording-Profile XML Reference](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/recording-profile-xml-reference)
- [Filtering Events using WPR](https://devblogs.microsoft.com/performance-diagnostics/filtering-events-using-wpr/)
- [Writing Events](https://learn.microsoft.com/en-us/windows/win32/etw/writing-events)

<a name="start-up" />

## Trace Windows Start-up ##
- [MSO-Scripts](Analyze-Windows-Boot#quickstart)<br/>
  &nbsp; &nbsp; _MSO-Scripts_\\`TraceCPU Start -Boot`<br/>
  &nbsp; &nbsp; `shutdown -r -t 0`<br/>
  &nbsp; &nbsp; _MSO-Scripts_\\`TraceCPU Stop -Boot`<br/>
  &nbsp; &nbsp; _MSO-Scripts_\\`TraceCPU View`

- Windows Performance Recorder (WPR) with Built-in Recording Profile‡<br/>
  &nbsp; &nbsp; `wpr -BootTrace -AddBoot CPU.Verbose -FileMode -InstanceName Trace-CPU.Boot`<br/>
  &nbsp; &nbsp; `shutdown -r -t 0`<br/>
  &nbsp; &nbsp; `wpr -BootTrace -StopBoot "$Env:TEMP\Trace-CPU.Boot.etl" -InstanceName Trace-CPU.Boot`<br/>
  &nbsp; &nbsp; `wpa "$Env:TEMP\Trace-CPU.Boot.etl"`

- Windows Performance Recorder UI (WPRUI)<br/>
  Run: wprui > More Options > Choose:
    - Performance Scenario = Boot
    - Detail Level = Verbose (or Light)
    - Logging Mode = File
    - Number of Iterations = 1
    - Resource Analysis: CPU Usage (etc.)
    - _Start ...and follow the directions._
    - _Finally, choose: Open in WPA_

- On/Off Capture Transition Tool (XBootMgr)‡<br/>
  &nbsp; &nbsp; `xbootmgr -trace boot -traceflags base+latency+dispatcher -stackwalk profile+cswitch+readythread`<br/>
  &nbsp; &nbsp; &nbsp; &nbsp; `-notraceflagsinfilename -postbootdelay 10 -resultpath $Env:TEMP`

  List available Kernel Flags / Groups (for -traceflags):<br/>
  &nbsp; &nbsp; `xperf -providers K`

  Finally, open in WPA:<br/>
  &nbsp; &nbsp; `wpa "$Env:TEMP\boot_1.etl"`

See Also:
- [Setting Up an AutoLogger with WPR](https://devblogs.microsoft.com/performance-diagnostics/setting-up-an-autologger-with-wpr/)
- [Track Driver Footprint and Dynamic Allocations During Boot](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/memory-footprint-optimization-exercise-3)

<a name="shut-down" />

## Trace Windows Shut-down ##
- [MSO-Scripts](Analyze-Windows-Boot#shutdown)‡<br/>
  &nbsp; &nbsp; `$Env:WPT_Mode="Shutdown"` or `set WPT_Mode=Shutdown`<br/>
  &nbsp; &nbsp; _MSO-Scripts_\\`TraceCPU Start`<br/>
  &nbsp; &nbsp; `shutdown -r -t 0`<br/>
  &nbsp; &nbsp; _MSO-Scripts_\\`TraceCPU Stop`<br/>
  &nbsp; &nbsp; _MSO-Scripts_\\`TraceCPU View`

- Windows Performance Recorder (WPR) with Built-in Recording Profile‡<br/>
  &nbsp; &nbsp; `wpr -Start CPU.Verbose -Shutdown -FileMode -InstanceName Trace-CPU.Shutdown`<br/>
  &nbsp; &nbsp; `shutdown -r -t 0`<br/>
  &nbsp; &nbsp; `wpr -Stop "$Env:TEMP\Trace-CPU.Shutdown.etl" -InstanceName Trace-CPU.Shutdown`<br/>
  &nbsp; &nbsp; `wpa "$Env:TEMP\Trace-CPU.Shutdown.etl"`

- Windows Performance Recorder UI (WPRUI)<br/>
  Run: wprui > More Options > Choose:
    - Performance Scenario = Shutdown
    - Detail Level = Verbose (or Light)
    - Logging Mode = File
    - Number of Iterations = 1
    - Resource Analysis: CPU Usage (etc.)
    - _Start ...and follow the directions._
    - _Finally, choose: Open in WPA_

- On/Off Capture Transition Tool (XBootMgr)‡<br/>
  &nbsp; &nbsp; `xbootmgr -trace shutdown -traceflags base+latency+dispatcher -stackwalk profile+cswitch+readythread`<br/>
  &nbsp; &nbsp; &nbsp; &nbsp; `-notraceflagsinfilename -noprepreboot -resultpath $Env:TEMP`

  List available Kernel Flags / Groups (for -traceflags):<br/>
  &nbsp; &nbsp; `xperf -providers K`

  Finally, open in WPA:<br/>
  &nbsp; &nbsp; `wpa "$Env:TEMP\shutdown_1.etl"`

### ‡ A Note on Environment Variables ###
_Commands herein use PowerShell format._

> PowerShell: `$Env:TEMP`<br/>
> CMD Window: `"%TEMP%"`
> 
> PowerShell: &nbsp; `$Env:WPT_Mode="Shutdown"`<br/>
> CMD Window: `set WPT_Mode=Shutdown`
