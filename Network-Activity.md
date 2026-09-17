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
  * Download and unzip a [Release of MSO-Scripts](https://github.com/microsoft/MSO-Scripts/releases).<br/>
    (_If you cloned the repository, you'll need to [build the WPA plug-in.](https://github.com/microsoft/MSO-Scripts/blob/main/src/NetBlame/README.md#setup)_)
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
Windows and many of its applications, such as Microsoft Office, use _WinHTTP, WinINet,_ and related services to communicate via network/internet.<br/>
Major browsers such as Chrome and Edge use _Chromium_ to communicate, as does the [WebView2](https://developer.microsoft.com/en-us/microsoft-edge/webview2) platform.<br/>
These and most every other network service are built on top of WinSock, which transfers data via the TCP/IP layer.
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
MSO-Scripts gathers the essential ETW events from TCP/IP, WinSock, WinINet, WinHTTP, Chromium, and other providers to create (using a custom WPA plugin) a detailed, correlated timeline and table of network activity:
* Server / DNS Name(s)
* URL
* IP Address & Port
* Protocol & Method
* Bytes sent/received
* Start Time & Duration
* Process & Threads
* Geolocation, and more...

![WPA Network View](https://github.com/microsoft/MSO-Scripts/assets/48113725/604106df-e774-43db-b947-de9e00531cfb)

> [!NOTE]
> Network traces collected on a pre-Windows 10 OS may not work with the custom plug-in loaded by `BETA\TraceNetwork View ...`
> In that case use the non-BETA version of TraceNetwork, which exposes network activity in a different way.

<a name="chromium" />

### Chromium (Chrome &amp; Edge browsers, and WebView2) ###
TraceNetwork collects and analyzes Chromium activity [beginning with release 1.0.1.0](https://github.com/Microsoft/MSO-Scripts/issues/50) (September 2026).

* _Optional:_ Close the Edge / Chrome Browser and kill all its processes:<br/>
  `TaskKill /f /im MSEdge.exe` or Chrome.exe, etc.
* `MSO-Scripts\BETA\TraceNetwork Start -JS`<br/>
  _Optional -JS is for [JavaScript Symbol Resolution](Symbol-Resolution#javascript)_

   _Launch and exercise the browser._
* `MSO-Scripts\BETA\TraceNetwork Stop`
* `MSO-Scripts\BETA\TraceNetwork View`

Chromium network activity shows up in two graphs/tables:
* The main *NetBlame URL Table* with: Protocol = Chromium
* The *NetBlame Chromium Requests* table, with Chromium-specific details

### Symbolic Call Stack Attribution ###
Each event which creates a network request registers the flow of code which led to that event, i.e. a _call stack_ (stackwalk) on that execution thread. However, network events are usually scheduled on one execution thread to occur soon thereafter on another thread. There may be many threads involved in the scheduling chain.

MSO-Scripts captures the activity of the Windows and Office [Thread Pools](https://learn.microsoft.com/en-us/windows/win32/procthread/thread-pools), and stitches them together to reveal the chain of events, even as far back as _WinMain_ (app launch).  To view these execution stacks, enable any of these four columns in the "NetBlame URL Table" tab via WPA's View Editor (ctrl+E):
* **First Stack:** the earliest available call stack which initiated the network request, nearest to _WinMain_.
* **Last Stack:** the call stack of the actual network request (often dispatched in a pool thread).
* **Middle Stacks:** an aggregation of call stacks (if any) between the First and Last Stack.
* **Full Stacks:** the aggregation of all call stacks leading to the network request, First + Middle + Last.

> [!NOTE]
> Stackwalking works on all platforms: Native (C, C++), Managed (C#, [CLR](https://learn.microsoft.com/en-us/dotnet/standard/clr) with `TraceNetwork Start -CLR`), and JavaScript (Chromium/[V8](https://v8.dev/docs) or [Chakra](https://en.wikipedia.org/wiki/Chakra_(JavaScript_engine)) with `TraceNetwork Start -JS`).
> However, stack chaining works only with Native code using the [Windows and/or Office Thread Pools](https://learn.microsoft.com/en-us/windows/win32/procthread/thread-pools).

<br/>

<a name='plugin' />

### How to Get the 'NetBlame' WPA Network Plug-in ###
* If you downloaded and unzipped [a Release of MSO-Scripts](https://github.com/microsoft/MSO-Scripts/releases), then **you're good to go!**

  Simply run: _MSO-Scripts\\_`BETA\TraceNetwork View`

  _TraceNetwork will automatically find the plug-in in this folder:_ _MSO-Scripts\\_`BETA\ADDIN`

* If you installed MSO-Scripts in one of these ways:
  - Cloned the repository: https://github.com/microsoft/MSO-Scripts.git
  - Downloaded and unzipped [the repository source](https://github.com/microsoft/MSO-Scripts/archive/refs/heads/main.zip)
  - Downloaded and unzipped [the source code of a Release](https://github.com/microsoft/MSO-Scripts/releases)

  ...then you will need to build the 'NetBlame' plug-in:
  1. Ensure that the .NET developer platform (dotnet.exe) [is installed](https://learn.microsoft.com/en-us/dotnet/core/install/windows#net-installer).
  2. On a command-line within the _NetBlame_ folder, run: `dotnet.exe build -c Release`

  _TraceNetwork will automatically find the plug-in under this folder:_ _MSO-Scripts\\_`src\NetBlame\bin\Release`

* See detailed build guidance at: [NetBlame/ReadMe.md](https://github.com/microsoft/MSO-Scripts/blob/main/src/NetBlame/README.md#setup)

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
