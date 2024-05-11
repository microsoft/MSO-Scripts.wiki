Event Tracing for Windows (ETW) can collect data from any of _thousands_ of different 'providers' originating from:
* Certain Applications (Office, Edge, Chrome, ...)
* Windows
* The CPU itself

MSO-Scripts enables specific ETW providers to analyze the behavior and resource usage of Windows Applications.

You can easily customize this in a variety of ways.

<a name="providers"/>

## ETW Providers ##
**Q.** How do I even know which providers are available?<br/>
**A.** ETW has these classes of data providers:
* [System Provider](https://learn.microsoft.com/en-us/windows/win32/etw/system-providers)
* [Event Provider](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/2-system-and-event-provider-definitions#event-providers)
* [Heap Event Provider](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/2-system-and-event-provider-definitions#heap-event-providers)
* [Hardware Counter](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/recording-pmu-events)

Available **System Providers** are [listed here](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/keyword-%2Din-systemprovider%2D#remarks), and their corresponding [stackwalk options](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/stack-wpa#remarks).

Each of these commands creates a list of registered **Event Providers**:
* `XPerf -providers`<br/>
_XPerf.exe is often adjacent to WPA.exe, or part of the [ADK](https://aka.ms/ADK)._
* `WPR -providers`
* `LogMan query providers`
* `wevtutil ep`

<a name="envvar"/>

## Environment Variables ##
Two environment variables provide a quick way to enable extra ETW providers without modifying scripts:

**<u>WPT_XPERF</u>** = _a list of ETW Event Provider definitions in ['XPerf -on' format](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/start#parameters), separated by '+'_

Format: `Name|GUID : KeywordFlags : Level : Stack` (_with additional definitions separated by '+'_)
* Name|GUID: &nbsp;Name or GUID of an ETW provider (_Mandatory_)
* KeywordFlags: &nbsp;64-bit numeric value indicating which subsets of events to enable (default = all) (_Optional_)
* Level: &nbsp;Logging level (0-255): 1=Critical, 2=Error, 3=Warning, 4=Information, 5=Verbose (default) (_Optional_)
* Stack: &nbsp;If present, a call stack will be collected for each event. (_Optional_)

**Example:** `Microsoft-Windows-TCPIP + Microsoft-Windows-RPC:::Stack + e53c6823-7bb8-44bb-90dc-3f86090d48a6:0x00A4:4:Stack`<br/>
**Interpretation:** _Add 3 ETW providers: TCPIP + RPC with stackwalk + Winsock-AFD with stackwalk, level 4, keyword 0x00A4_

**<u>WPT_WPRP</u>** = _a list of WPR Recording Profile descriptions; semicolon-separated_

* Full path with profile name: `c:\MyProfiles\MyProfile.wprp!ProfileName`<br/>
_To see a list of available Profile Names, run:_ `WPR -Profiles c:\MyProfiles\MyProfile.wprp`
* Relative path with profile name: `.\WPRP\OtherProfile.wprp!ProfileName` (_relative to the script's folder_)<br/>
or `..\WPRP\OtherProfile.wprp!ProfileName` (_relative to the root script folder_)
* The name of a Built-in Recording Profile, eg. `Registry`<br/>
_To see a list of available Built-in Recording Profiles, run:_ `WPR -Profiles`
> [!NOTE]
> Separate WPRP Recording Profiles can create separate recording sessions, which may record duplicate copies of certain events, and could max out WPR's session limit. MSO-Scripts avoids this by giving all `<EventCollector>` elements the same name: "MSO Event Collector"<br/>
> See: [Controlling the Event Session Name](https://devblogs.microsoft.com/performance-diagnostics/controlling-the-event-session-name-with-the-instance-name/)]

## Modifying the Scripts (Advanced) ##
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
  * Find and add to the `<SystemProvider>` and `<SystemProviderId>` records.<br/>
See [System and Event Provider Definitions](https://docs.microsoft.com/en-us/windows-hardware/test/wpt/2-system-and-event-provider-definitions)

## CPU Monitor Counters ##


<!-- https://learn.microsoft.com/en-us/windows-hardware/test/wpt/recording-pmu-events -->
<!-- https://devblogs.microsoft.com/performance-diagnostics/recording-hardware-performance-pmu-events-with-complete-examples/ -->

<!-- WPR -pmcsources -->

<!-- WPA: https://devblogs.microsoft.com/performance-diagnostics/wpa-intro/ -->