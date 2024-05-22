#### Q: Which apps are talking to the internet? ####
#### Q: Which servers/URLs are they using, and how much data is being transferred? ####
#### Q: What code is responsible!? ####
#### A: _MSO-Scripts is uniquely able to answer these questions and more!_ ####

### <u>Short Story</u> ###

* MSO-Scripts gathers and correlates key network events from essential network providers:<br/>
TCP/IP, WinSock, WinINet, WinHTTP, LDAP, URLMon, Chromium, DNS

* It also stitches together symbolic call stacks across various threads to identify the native code which originated each network action.

* A WPA add-in organizes the data into a timeline and activity table.

### <u>Quick Start</u> ###
  * _MSO-Scripts_\\`BETA\TraceNetwork Start`<br/>
  _Launch the app. Exercise the code._
  * _MSO-Scripts_\\`BETA\TraceNetwork Stop`
  * _MSO-Scripts_\\`BETA\TraceNetwork View`

  For complete details:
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
