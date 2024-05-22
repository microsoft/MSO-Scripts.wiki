#### Q: Which apps are talking to the network/internet? ####
#### Q: Which servers/URLs are they using, and how much data is being transferred? ####
#### Q: What code is responsible!? ####
#### A: _MSO-Scripts is uniquely able to answer these questions and more!_ ####

### <u>Short Story</u> ###

* MSO-Scripts gathers and correlates key ETW events from essential network providers:<br/>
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
  * _MSO-Scripts_\\`BETA\TraceNetwork Start`<br/>
  _Launch the app. Exercise the code._
  * _MSO-Scripts_\\`BETA\TraceNetwork Stop`
  * _MSO-Scripts_\\`BETA\TraceNetwork View`

  List all options:
  * _MSO-Scripts_\\`BETA\TraceNetwork -?`

### <u>Long Story</u> ###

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
