### Q: What exactly is MSO-Scripts? ###
**A:** It is a script-set which greatly facilitates capturing, analyzing, and attributing<br/>
&nbsp; &nbsp; application and system resource usage via Event Tracing for Windows [[(ETW)|https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/event-tracing-for-windows--etw-]].<br/>
&nbsp; &nbsp; _It also includes a viewer add-in for [analyzing network connections and activity](Network-Activity)._

### Q: What are the system requirements for using MSO-Scripts? ###
**A1:** To capture a trace requires:
* Any version of Windows 11+, 10, 8.1, 8.0, 7
* Windows Performance Recorder [[(WPR)|https://learn.microsoft.com/en-us/windows-hardware/test/wpt/windows-performance-recorder]] (_pre-installed on Windows 10, 11+; otherwise available in the [[Windows 8.1 WPT/ADK|https://aka.ms/ADK]]_)
* Any PowerShell v2+ (_pre-installed on Windows_)
* A Windows account with Administrator privilege level

**A2:** To view / analyze a trace requires:
* Any version of Windows 11+, 10, 8.1
* The Windows Performance Analyzer [[(WPA)|https://apps.microsoft.com/detail/9n0w1b2bxgnz]]
* Any PowerShell v2+ (_pre-installed on Windows_)

### Q: What types of applications does it work with? ###
**A:** MSO-Scripts was specially designed to work with Microsoft Office and Windows.<br/>
In fact, it works well with [any application type](Symbol-Resolution):
* **Native:** C++ / C / Assembly
* **Managed:** C# / Common Language Runtime
* **JavaScript:** Chromium/V8 / Chakra

<a name="QuickStart" />

### Q: How do I get started? ###
* Either download and unzip [a recent Release](../releases), or clone the Repository (select `<> Code` on [the main page](..)).<br/>
* For analysis, also get the Windows Performance Analyzer [(WPA)](https://apps.microsoft.com/detail/9n0w1b2bxgnz)<br/>
  Or run: `winget install "Windows Performance Analyzer"`<br/>
  _Or download and install the Windows Performance Toolkit (WPT) from the appropriate version of the [Windows ADK](https://aka.ms/ADK)_

* Capture and analyze your first CPU trace:
  * _MSO-Scripts_\\`TraceCPU Start`<br/>
  _Exercise the application/scenario._
  * _MSO-Scripts_\\`TraceCPU Stop`
  * _MSO-Scripts_\\`TraceCPU View` &nbsp; _Launches the [Windows Performance Analyzer](https://devblogs.microsoft.com/performance-diagnostics/wpa-intro/)_

> [!Important]
> If the PowerShell script does not run, you can instead run the Batch script: _MSO-Scripts_\\`TraceCPU.BAT ...`<br/>
> See below: [What if I can't run PowerShell scripts in my environment?](#policy)

 &nbsp; &nbsp; [See the Wiki: TraceCPU](https://github.com/microsoft/MSO-Scripts/wiki/CPU-and-Threads)<br/>
 &nbsp; &nbsp; [See also: WPA - Performance and Diagnostics](https://devblogs.microsoft.com/performance-diagnostics/tag/wpa/)

<a name="policy" />

### Q: What if I can't run PowerShell scripts in my environment? ###
**A:** PowerShell's [Execution Policy](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies), [Mark of the Web](https://github.com/microsoft/MSO-Scripts/issues/39), and [Session Language Mode](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_language_modes) are safety features which help prevent the execution of potentially malicious scripts.
* Within PowerShell, always run scripts using a path: `<path>\TraceCPU Status`<br/>
  Even if it's in the current folder, run: `.\TraceCPU Status`
* OR Try running the corresponding batch/CMD script: `cmd /c <path>\TraceCPU.BAT Status`
* OR Set a temporary Execution Policy. Run: `PowerShell -EP unrestricted <path>\TraceCPU.ps1 Status`
* OR Use (_as allowed by your IT Administrator_): [PowerShell's Set-ExecutionPolicy](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
* OR If Powershell reports "`Security warning: Run only scripts that you trust...`" then see **Mark of the Web**, below.
* OR If Powershell reports "`TraceCPU.ps1 is not digitally signed. You cannot run this script...`" then see **Mark of the Web**, below.
* OR Review the [PowerShell Session Language Mode](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_language_modes). _Required: FullLanguage or RestrictedLanguage_
* OR Run the raw [WPR](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/windows-performance-recorder) commands:
  * Run the MSO-Scripts commands with the -verbose option on a non-locked-down device,<br/>
    noting the underlying WPR -Start and -Stop commands:<br/>
    `TraceCPU Start -verbose`<br/>
    `TraceCPU Stop -verbose`
  * Copy the referenced .WPRP (XML) files to the locked-down device.
  * Run the WPR commands in the locked-down environment (Admin CMD).<br/>
    _WPR.exe is pre-installed on Windows 10/11+._
  * Copy the resulting .ETL trace file back to the first device and run:<br/>
    `TraceCPU View -Path "<path>\<trace>.etl"`

> [!TIP]
> The "**Mark of the Web**" (MotW) is how Windows identifies files downloaded from the internet as being potentially unsafe.
> * For PowerShell, attempting to run MotW script files results in:<br/>`Security warning: Run only scripts that you trust...`<br/>
> * Or if the current [Execution Policy](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies) is 'RemoteSigned' then you will get:<br/>
> `TraceCPU.ps1 is not digitally signed. You cannot run this script on the current system.`<br/>
> * MotW is implemented as an [NTFS alternate stream](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-fscc/c54dec26-1551-4d3a-a0ea-4fa40f848eb3) named _Zone.Identifier_, eg.:<br/>
> `TraceCPU.ps1:ZoneIdentifier`<br/>
> * To remove the "Mark of the Web":
>   - Run the corresponding batch script: &nbsp; _MSO-Scripts\\_`TraceCPU.BAT Status`
>   - OR use PowerShell's [Unblock-File](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/unblock-file) command:
>   &nbsp; `Unblock-File *.ps1 -v`

<a name="WPA-Reference" />

### Q: Where can I learn more about how to use the Windows Performance Analyzer (WPA)?
* [Windows Performance Analyzer - Main Page](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/windows-performance-analyzer)
- [Windows Performance Analyzer "WPA" Intro](https://devblogs.microsoft.com/performance-diagnostics/wpa-intro/)
* [WPA Table and Graph Configurations, Part 1](https://devblogs.microsoft.com/performance-diagnostics/wpa-table-graph-configurations-part-1/) &amp; [Part 2](https://devblogs.microsoft.com/performance-diagnostics/wpa-table-graph-configurations-part-2/)
- [Windows Performance Analyzer step-by-step guide](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpa-step-by-step-guide)
* [Windows Performance Analyzer (WPA) Usage Guide](https://github.com/microsoft/terminal/wiki/Windows-Performance-Analyzer-(WPA)-Usage-Guide/92e36733cb716bef2844cb9524258bd5d5433e17)
- [WPA Annotations](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/annotations#legacy-annotation): _Organize as you Analyze!_
* [Windows Performance Toolkit: Defrag Tools #40](https://learn.microsoft.com/en-us/shows/defrag-tools/40-wpt-wpr-wpa) _Video_
- [Windows Performance Analyzer - Microsoft Store](https://apps.microsoft.com/detail/9n0w1b2bxgnz)

<a name="Videos" />

### Q: Are there videos specific to this toolset? ###
**A:** Yes - [Windows Performance Deep Dive](https://www.youtube.com/playlist?list=PLK7x5non_QDrnObIXO2l7r-mhoxmQeRXx) (YouTube)

> [![MSO-Scripts: Introduction](https://i.ytimg.com/vi/7Ko0qaG18bI/mqdefault.jpg)](https://www.youtube.com/watch?v=7Ko0qaG18bI&list=PLK7x5non_QDrnObIXO2l7r-mhoxmQeRXx&index=1)<br/>
> &nbsp; &nbsp; &nbsp; **MSO-Scripts: Introduction** (_Video Link_)

<a name="Non-Windows" />

### Q: Are similar tracing/analysis tools available on other platforms? ###
**A1:** See these Microsoft-created analysis tools for non-Windows platforms:
* [Performance analysis tools for Android, Linux, and Chromium](https://devblogs.microsoft.com/performance-diagnostics/author/ivanberg/)<br/>
* [PerfCollect](https://learn.microsoft.com/en-us/aspnet/core/performance/diagnostic-tools#perfcollect) (PerfView for Linux) and other options

**A2:** Or for Apple's iOS, see Xcode Instruments and D-Trace:
* [Instruments Tutorial](https://developer.apple.com/tutorials/instruments)
* [Instruments Help Topics](https://developer.apple.com/library/archive/documentation/AnalysisTools/Conceptual/instruments_help-collection/Chapter/Chapter.html)
* [D-Trace Toolkit Repo](https://github.com/apple-oss-distributions/dtrace/blob/main/DTTk/Guide) and [FAQ](https://github.com/apple-oss-distributions/dtrace/blob/main/DTTk/Docs/Faq)