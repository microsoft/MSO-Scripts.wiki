Microsoft Office applications are able to provide extra logging which, along with an ETW trace, can help to troubleshoot issues.

### <u>The Short Story</u> ###

Various types of [logging](https://learn.microsoft.com/en-us/microsoft-365/troubleshoot/diagnostic-logs/collect-office-diagnostic-logs) can be enabled in Microsoft Office applications (Word, Excel, PowerPoint, OneNote, Classic Outlook).

* All of the trace scripts capture certain Office-specific event pairs to facilitate performance analysis.

* The **TraceOffice** script enables application-generated logs and [ETW-generated traces](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/event-tracing-for-windows--etw-) for Word, Excel, PowerPoint and OneNote, which are automatically gathered and zipped into one, for later analysis.

* The **TraceOutlook** script additionally enables, gathers, and zips the [logs](https://support.microsoft.com/en-us/topic/how-to-enable-global-and-advanced-logging-for-microsoft-outlook-15c74560-2aaa-befd-c256-7c8823b1aefa) and traces for Classic Outlook.

### <u>Quick Start</u> ###

#### <u>Trace and Log: Word, Excel, PowerPoint, OneNote</u> ####

  * Download and unzip [a recent Release](../releases), or clone the Repository: [`<> Code ↓`](..)<br/>
  * _MSO-Scripts_\\`TraceOffice Start [-All]`<br/>
  _Launch and exercise one or more Office apps. Then quit the apps._
  * _MSO-Scripts_\\`TraceOffice Stop`
  * _MSO-Scripts_\\`TraceOffice View`

  List all options:
  * _MSO-Scripts_\\`TraceOffice -?`

#### <u>Trace and Log: Classic Outlook</u> ####

  * Download and unzip [a recent Release](../releases), or clone the Repository: [`<> Code ↓`](..)<br/>
  * _MSO-Scripts_\\`TraceOutlook Start [-All]`<br/>
  _Launch and exercise Outlook. Then quit Outlook._
  * _MSO-Scripts_\\`TraceOutlook Stop`
  * _MSO-Scripts_\\`TraceOutlook View`

  List all options:
  * _MSO-Scripts_\\`TraceOutlook -?`

> [!IMPORTANT]
> If the PowerShell script does not run, you can instead run the Batch script: _MSO-Scripts_\\`TraceOffice.BAT ...`<br/>
> See: [What if I can't run PowerShell scripts in my environment?](Frequently-Asked-Questions#policy)

<br/>

### <u>The Long Story</u> ###

#### Office-specific ETW Logging ####

All MSO-Scripts traces capture several classes of Office events which are mostly organized as Start/Stop pairs:
* **High Value Activities:†** App Launch, Load, Save, etc.<br/>
  These appear in the top chart/table of the 'Office Events' tab in WPA.<br/>
* **Code Markers:** A set of named event pairs showing elapsed time for various (_sometimes cryptic_) activities within MS Office apps.<br/>
  These appear in the second chart/table of the 'Office Events' tab in WPA.
* **Generic Events:** ProcessStart/Stop, Office Session Information, etc.<br/>
  These appear in the third chart/table of the 'Office Events' tab in WPA.
> [!NOTE]
> **†** The **High Value Activity** events are logged <u>only</u> when _Optional Diagnostic Data_ is enabled within the MS Office apps:<br/>
> `Options > Trust Center Settings > Privacy Settings > Enable: Send additional diagnostic data and usage to Microsoft`

> [!CAUTION]
> The **High Value Activity** and **Code Marker** events are organized using [Regions of Interest](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/creating-a-regions-of-interest-file) and based on internal logging mechanisms, which are subject to change.

#### Unified Logging Service (ULS) ####
* In older versions of MS Office, ULS Logging was enabled via cryptic registry values located here:<br/>
  `HKEY_CURRENT_USER\SOFTWARE\Microsoft\Office\16.0\Common\ExperimentEcs\<AppName>\Overrides`<br/>
  The resulting diagnostic log files are created here: `%TEMP%\Diagnostics\<ProcessName>\*.log`
* In more recent versions of MS Office, ULS logs are created by default.
* Microsoft [provides a script](https://learn.microsoft.com/en-us/microsoft-365/troubleshoot/diagnostic-logs/collect-office-diagnostic-logs) for controlling the diagnostic log files.
* Similarly, the TraceOffice and TraceOutlook scripts control the diagnostic log files (via registry) for:<br/>
  `<AppName> = Word, Excel, PowerPoint, OneNote; Outlook`<br>
  They gather the logs from:<br>
  `%TEMP%\Diagnostics\<ProcessName> = WinWord, Excel, PowerPnt, OneNote; Outlook`

> [!TIP]
> There is a registry key to control the default state for _all_ of MS Office ULS Logging.<br/>
> To disable ULS logging in Office by default:<br/>
> `HKEY_CURRENT_USER\SOFTWARE\Microsoft\Office\16.0\Common\ExperimentEcs\`ALL`\Overrides!ofzh3kkunwubxh0 = "false" [REG_SZ]`

#### Classic Outlook ####

Outlook can generate further [Global Logging](https://support.microsoft.com/en-us/topic/how-to-enable-global-and-advanced-logging-for-microsoft-outlook-15c74560-2aaa-befd-c256-7c8823b1aefa), which the TraceOutlook script also enables.

#### Capturing All Logs and ETW Providers ####

Additional logging is enabled with the -All switch: `TraceOffice/Outlook Start -All`
* Network tracing is enabled, to be viewed with: `TraceNetwork View -Path <path>\MSO-TraceOffice/Outlook.etl`
* For Outlook, [Advanced Logging](https://support.microsoft.com/en-us/topic/how-to-enable-global-and-advanced-logging-for-microsoft-outlook-15c74560-2aaa-befd-c256-7c8823b1aefa) is enabled.
* Customized, Extra Logging is enabled.

#### Customized, Extra Logging ####
The TraceOffice.ps1 and TraceOutlook.ps1 scripts can be modified and customized to gather [even more log types](#documentation).<br/>
See `$ExtraLogs`, therein.

#### Standard User vs. Administrator ####

A common scenario? Apps run in a Standard User environment, but ETW traces require Administrator privilege.
* When _not_ run as Administrator, the TraceOffice and TraceOutlook scripts will enable and gather only the application-generated log files.
* When run as Administrator, the scripts may see a CURRENT_USER registry root and a LOCALAPPDATA filesystem root different from what the applications see. In that case the scripts set registry values and gather logging files using both sets of roots.

#### Verbose ####
* `TraceOffice/Outlook Start  [-All] -Verbose` : Reveal the [WPR command](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/windows-performance-recorder) and its recording profiles.
* `TraceOffice/Outlook Status [-All] -Verbose` : Reveal the registry logging values set and the ETW providers enabled.
* `TraceOffice/Outlook Stop   [-All] -Verbose` : Reveal the ETW providers enabled, and the log files and ETW trace file collected.

<a name="documentation" />

### <u>Additional Documentation</u> ###
* [**Diagnostic Logs for MS Office Apps**](https://learn.microsoft.com/en-us/microsoft-365/troubleshoot/diagnostic-logs/collect-office-diagnostic-logs)
* [**How to Enable MS Office Logging**](https://learn.microsoft.com/en-us/office/troubleshoot/diagnostic-logs/how-to-enable-office-365-proplus-uls-logging)
* [**How to Enable Global and Advanced Logging for MS Outlook**](https://support.microsoft.com/en-us/topic/how-to-enable-global-and-advanced-logging-for-microsoft-outlook-15c74560-2aaa-befd-c256-7c8823b1aefa)
* [**What is the Enable Logging (Troubleshooting) Option in MS Outlook?**](https://support.microsoft.com/en-us/office/what-is-the-enable-logging-troubleshooting-option-0fdc446d-d1d4-42c7-bd73-74ffd4034af5)
* [Diagnostic Log Collection in Support and Recovery Assistant](https://learn.microsoft.com/en-us/microsoft-365/troubleshoot/diagnostic-logs/diagnostic-log-collection-in-support-and-recovery-assistant)
* [Scan Outlook using MS Support and Recovery Assistant](https://learn.microsoft.com/en-US/outlook/troubleshoot/performance/how-to-scan-outlook-by-using-microsoft-support-and-recovery-assistant)
* [Log Files for Office Updates](https://learn.microsoft.com/en-us/archive/msdn-technet-forums/f22ab205-3dda-4d94-ab8c-3e04b82a12ab)
* [Troubleshoot Setup Problems in MS Office](https://learn.microsoft.com/en-us/office/troubleshoot/installation/office-setup-issues)
* [Overview of Diagnostic Log Files for MS Office](https://support.microsoft.com/en-us/office/overview-of-diagnostic-log-files-for-office-fba86aac-70dc-4858-ae1f-ec2034346cdf)
* [Diagnostic Data in Microsoft 365](https://support.microsoft.com/en-us/office/diagnostic-data-in-microsoft-365-f409137d-15d3-4803-a8ae-d26fcbfc91dd)
* [Using the Diagnostic Data Viewer with MS Office](https://support.microsoft.com/en-us/office/using-the-diagnostic-data-viewer-with-office-cf761ce9-d805-4c60-a339-4e07f3182855)
* [Change MS Office Diagnostics Settings](https://support.microsoft.com/en-us/topic/change-office-diagnostics-settings-edf47acc-fee8-4e68-b9f7-3945ad6f81e7)
* [Enable Trust Center Logging TCDiag](https://techcommunity.microsoft.com/t5/microsoft-365-apps-for/enable-trust-center-logging-tcdiag/m-p/3881359)
