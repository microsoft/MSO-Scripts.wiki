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
  * Download and unzip [MSO-Scripts](../archive/refs/heads/main.zip).<br/>
  * _MSO-Scripts_\\`BETA\TraceNetwork Start`<br/>
  _Launch the app. Exercise the code._
  * _MSO-Scripts_\\`BETA\TraceNetwork Stop`
  * _MSO-Scripts_\\`BETA\TraceNetwork View`

  List all options:
  * _MSO-Scripts_\\`BETA\TraceNetwork -?`

> [!IMPORTANT]
> If the PowerShell script does not run, you can instead run the Batch script: _MSO-Scripts_\\`BETA\TraceNetwork.BAT ...`<br/>
> See: [What if I can't run PowerShell scripts in my environment?](Frequently-Asked-Questions#policy)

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
MSO-Scripts gathers the essential ETW events from TCP/IP, WinSock, WinINet, WinHTTP and other providers to create a detailed, correlated timeline and table of network activity:
* Server / DNS Name(s)
* URL
* IP Address & Port
* Protocol & Method
* Bytes sent/received
* Start Time & Duration
* Process & Threads

![WPA Network View](https://github.com/microsoft/MSO-Scripts/assets/48113725/604106df-e774-43db-b947-de9e00531cfb)

<a name="chromium" />

### Chromium (Chrome, Edge, WebView2) ###
The Chromium network engine is able to emit ETW events related to its activity, URLs and the like.<br/>
However, these events are not currently able to correlate well with the other ETW providers.<br/>
Therefore they are exposed in a separate "Chromium Events" tab.

### Symbolic Call Stack Attribution ###
Each event which creates a network request registers the flow of code which led to that event, i.e. a _call stack_ (stackwalk) on that execution thread. However, network events are usually scheduled on one execution thread to occur soon thereafter on another thread. There may be many threads involved in the scheduling chain.

MSO-Scripts captures the activity of the Windows and Office [Thread Pools](https://learn.microsoft.com/en-us/windows/win32/procthread/thread-pools), and stitches them together to reveal the chain of events, even as far back as _WinMain_ (app launch).  To view these execution stacks, enable any of these four columns in the "NetBlame URL Table" tab via WPA's View Editor (ctrl+E):
* **First Stack:** the earliest available call stack which initiated the network request, nearest to _WinMain_.
* **Last Stack:** the call stack of the actual network request (often dispatched in a pool thread).
* **Middle Stacks:** an aggregation of call stacks (if any) between the First and Last Stack.
* **Full Stacks:** the aggregation of all call stacks leading to the network request, First + Middle + Last.

> [!NOTE]
> Stackwalking works on all platforms: Native (C, C++), Managed (C#, [CLR](https://learn.microsoft.com/en-us/dotnet/standard/clr) with `Start -CLR`), and JavaScript (V8, [Chakra](https://en.wikipedia.org/wiki/Chakra_(JavaScript_engine)) with `Start -JS`).
> However, stack chaining works only with Native code using the [Windows and/or Office Thread Pools](https://learn.microsoft.com/en-us/windows/win32/procthread/thread-pools).

> [!NOTE]
> In the current version of the NetBlame add-in for WPA, when there is _exactly one_ thread's call stack leading to a network request, it appears in _both columns_: First Stack and Last Stack.  This can be useful in some scenarios, confusing in others.

<br/>

**<u>See Also</u>**<br/>
- [Network Activity: Deep Dive](https://www.youtube.com/watch?v=YL0kZXq-bIU) (YouTube)<br/>
- [Introduction to Network Trace Analysis](https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/bg-p/CoreInfrastructureandSecurityBlog/label-name/WillAftring)<br/>
- [Symbol Resolution](Symbol-Resolution)

