#### Q: Which apps are talking to the network/internet? ####
#### Q: Which servers/URLs are they using, and how much data is being transferred? ####
#### Q: What code is responsible!? ####
#### A: _MSO-Scripts is uniquely able to answer these questions and more!_ ####

### <u>Short Story</u> ###

* MSO-Scripts gathers and correlates key ETW events from common network providers:<br/>
[TCP/IP](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/cc732974(v=ws.10)),
[WinSock](https://learn.microsoft.com/en-us/windows/win32/winsock/windows-sockets-start-page-2),
[WinHTTP](https://learn.microsoft.com/en-us/windows/win32/winhttp/about-winhttp),
[LDAP](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ldap/what-is-ldap),
[WinINet](https://learn.microsoft.com/en-us/windows/win32/wininet/about-wininet),
[URLMon](https://techcommunity.microsoft.com/t5/ask-the-performance-team/under-the-hood-wininet/ba-p/372499),
[Chromium](https://www.chromium.org/developers/design-documents/network-stack/network-stack-use-in-chromium/),
[DNS](https://learn.microsoft.com/en-us/windows/win32/dns/about-dns)

* It also stitches together symbolic call stacks across various threads to identify the native code which originated each network connection.

* A WPA add-in organizes the data into a timeline and activity table.

### <u>Quick Start</u> ###
  * Download and unzip a Release of [MSO-Scripts](../releases).<br/>
    (_If you cloned the repository, you'll need to [build the WPA plug-in.](#plugin)_)
  * _MSO-Scripts_\\`BETA\TraceNetwork Start`<br/>
  _Launch the app. Exercise the code._
  * _MSO-Scripts_\\`BETA\TraceNetwork Stop`
  * _MSO-Scripts_\\`BETA\TraceNetwork View`

  List all options:
  * _MSO-Scripts_\\`BETA\TraceNetwork -?`

> [!IMPORTANT]
> If the PowerShell script does not run, you can instead run the CMD/Batch script:<br/>
> _MSO-Scripts_\\`BETA\TraceNetwork.BAT ...`<br/>
> See: [What if I can't run PowerShell scripts in my environment?](Frequently-Asked-Questions#policy)

> [!NOTE]
> MSO-Scripts has two scripts named `TraceNetwork`, one in the root folder and one in the BETA folder.<br/>
> These two scripts collect the same data, but `BETA\TraceNetwork View` uses a special WPA plug-in to easily analyze network activity.

<br/>

### <u>Long Story</u> ###
Windows and many of its applications, such as Microsoft Office, use WinHTTP, WinINet, and related services to communicate via network/internet.<br/>
These and most every other Windows-based network service are built on top of WinSock, which communicates via the TCP/IP layer.
```mermaid
---
title: Simplified Network Layer Diagram
---
flowchart TD;
   WinSock-->TCP/IP
   WinHTTP-->WinSock
   WinINet-->WinSock
   LDAP-->WinSock
   Chromium-->WinSock
   TCP/IP-.->Network{{Network / Internet}}
```
MSO-Scripts gathers the essential ETW events from TCP/IP, WinSock, WinINet, WinHTTP and other providers to create (using a custom WPA plugin) a detailed, correlated timeline and table of network activity:
* Server / DNS Name(s)
* URL
* IP Address & Port
* Protocol & Method
* Bytes sent/received
* Start Time & Duration
* Process & Threads

![WPA Network View](https://github.com/microsoft/MSO-Scripts/assets/48113725/604106df-e774-43db-b947-de9e00531cfb)

> [!NOTE]
> Network traces collected on a pre-Windows 10 OS may not work with the custom plug-in loaded by `BETA\TraceNetwork View ...`
> In that case use the non-BETA version of TraceNetwork, which exposes network activity in a different way..

<a name="chromium" />

### Chromium (Chrome, Edge, WebView2) ###
The Chromium network engine is able to emit ETW events related to its activity, including URLs.<br/>
However, these events do not correlate well with the other, underlying ETW Network providers,
and therefore they are not processed by the WPA add-in, and **they do not show up in the "NetBlame URL Table" tab.**
(In that tab, under the Browser process, you will still find the underlying WinSock and TcpIp events, which do not reveal the URLs.)

To view Chromium's URLs and related activity, here are three options:
1. Use the "Chromium Events" tab (from the command: `BETA\TraceNetwork View`).<br/>
   &nbsp; &nbsp; This view uses a [Regions of Interest](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/regions-of-interest) specification to organize a subset of Chromium events in a useful way.
2. Use the experimental _TraceEdgeChrome_ script to capture an alternate trace of Edge / Chrome / WebView2 activity.
   * Optional: Close the Edge / Chrome Browser and kill all its processes: `TaskKill /f /im MSEdge.exe` _or Chrome.exe, etc._
   * _MSO-Scripts_\\`BETA\TraceEdgeChrome Start -JS`
   * _Launch and exercise the browser._
   * _MSO-Scripts_\\`BETA\TraceEdgeChrome Stop`
   * _MSO-Scripts_\\`BETA\TraceEdgeChrome View`<br/>
   This view has two charts/tables:<br/>
   a. Annotated Generic Events: In the 'Annotation' column find the "URL" annotation for the process of interest.<br/>
   &nbsp; &nbsp; (_The URL itself is usually in Field 3 or 4._)<br/>
   b. Regions of Interest: Corresponding Begin/End events are paired and charted to show elapsed time.
3. Load the alternate WPA View Profile: &nbsp; &nbsp; Profiles > Apply > Browse > ...<br/>
   _MSO-Scripts_\\`BETA\WPAP\MSEdge.wpaProfile` &nbsp; (_the default view for_ `TraceEdgeChrome`)<br/>
   &nbsp; &nbsp; &nbsp; &nbsp; a. Lists generic Browser events, where URL-bearing events are annotated: "URL"<br/>
   &nbsp; &nbsp; &nbsp; &nbsp; b. Corresponding Begin/End events are paired and charted to show elapsed time.<br/>
   _MSO-Scripts_\\`WPAP\EdgeRegions.wpaProfile` &nbsp; (_a default view for_ `TraceNetwork`)<br/>
   &nbsp; &nbsp; &nbsp; &nbsp; a. Organizes a subset of Chromium events in a useful way.

> [!NOTE]
> Stack walk information for Chromium events is available in the 'Generic Events' tables in the `MSEdge.wpaProfile` view profile (the default view profile for the `TraceEdgeChrome` script).
> * Ensure: Trace > Load Symbols
> * Enable the 'Stack' column (Ctrl-E)
> * See also [Symbol Resolution: JavaScript](Symbol-Resolution#javascript)

### Symbolic Call Stack Attribution ###
Each event which creates a network request registers the flow of code which led to that event, i.e. a _call stack_ (stackwalk) on that execution thread. However, network events are usually scheduled on one execution thread to occur soon thereafter on another thread. There may be many threads involved in the scheduling chain.

MSO-Scripts captures the activity of the Windows and Office [Thread Pools](https://learn.microsoft.com/en-us/windows/win32/procthread/thread-pools), and stitches them together to reveal the chain of events, even as far back as _WinMain_ (app launch).  To view these execution stacks, enable any of these four columns in the "NetBlame URL Table" tab via WPA's View Editor (ctrl+E):
* **First Stack:** the earliest available call stack which initiated the network request, nearest to _WinMain_.
* **Last Stack:** the call stack of the actual network request (often dispatched in a pool thread).
* **Middle Stacks:** an aggregation of call stacks (if any) between the First and Last Stack.
* **Full Stacks:** the aggregation of all call stacks leading to the network request, First + Middle + Last.

> [!NOTE]
> Stackwalking works on all platforms: Native (C, C++), Managed (C#, [CLR](https://learn.microsoft.com/en-us/dotnet/standard/clr) with `TraceNetwork Start -CLR`), and JavaScript (Chromium/V8, [Chakra](https://en.wikipedia.org/wiki/Chakra_(JavaScript_engine)) with `TraceNetwork Start -JS`).
> However, stack chaining works only with Native code using the [Windows and/or Office Thread Pools](https://learn.microsoft.com/en-us/windows/win32/procthread/thread-pools).

<br/>

<a name='plugin' />

### How to Get the WPA Network Plug-in ('NetBlame') ###
* If you downloaded and unzipped a [Release](../releases) of MSO-Scripts, then **you're good to go!**

  Simply run: _MSO-Scripts\\_`BETA\TraceNetwork View`

  _TraceNetwork will automatically find the plug-in in this folder:_ _MSO-Scripts\\_`BETA\ADDIN`

* If you installed MSO-Scripts in one of these ways:
  - Cloned the repository: [[https://github.com/microsoft/MSO-Scripts.git]]
  - Downloaded and unzipped [the repository source](../archive/refs/heads/main.zip)
  - Downloaded and unzipped [the source code of a Release](../releases)

  ...then you will need to build the 'NetBlame' plug-in:
  1. Ensure that the .NET developer platform (dotnet.exe) [is installed](https://learn.microsoft.com/en-us/dotnet/core/install/windows#net-installer).
  2. On a command-line within the _NetBlame_ folder, run: `dotnet.exe build -c Release`

  _TraceNetwork will automatically find the plug-in under this folder:_ _MSO-Scripts\\_`NetBlame\bin\Release`

<br/>

**<u>Credit</u>**<br/>

Information in the GeoLocation column comes from [IP-API](https://www.ip-api.com/), which provides 45 free queries / min.
<br/>

**<u>See Also</u>**<br/>
- [**Network Activity: Deep Dive**](https://www.youtube.com/watch?v=YL0kZXq-bIU) (YouTube)<br/>
- [Introduction to Network Trace Analysis](https://techcommunity.microsoft.com/tag/WillAftring)<br/>
- Networking: Defrag Tools #128/129 [Part 1](https://learn.microsoft.com/en-us/shows/defrag-tools/128-networking-part-1) / [Part 2](https://learn.microsoft.com/en-us/shows/defrag-tools/129-networking-part-2) (_Videos_)
- [Symbol Resolution](Symbol-Resolution)

<br/>

> [![MSO-Scripts: Introduction](https://i.ytimg.com/vi/YL0kZXq-bIU/mqdefault.jpg)](https://www.youtube.com/watch?v=YL0kZXq-bIU&list=PLK7x5non_QDrnObIXO2l7r-mhoxmQeRXx&index=2)<br/>
> &nbsp; &nbsp; &nbsp; **MSO-Scripts: Introduction** (_Video Link_)
