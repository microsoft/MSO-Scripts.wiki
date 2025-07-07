Which apps are keeping that disk busy? What are they doing?<br/>
Does your app do efficient or chatty I/O?<br/>
What code is responsible?<br/>
_Or is it the virus scanner!?_

### <u>Short Story</u> ###
**File I/O:** Higher / application-level interaction with disk devices and [\\\\UNC paths](https://learn.microsoft.com/en-us/windows/win32/fileio/network-i-o-concepts).<br/>
**Disk I/O:** Lower / hardware-level interaction with disk devices.<br/>
**Minifilter:** A Windows I/O filter driver for intercepting and processing File I/O (used by virus scanners, etc).

### <u>Quick Start</u> ###
  * Either download and unzip [a recent Release](../releases), or clone the Repository: [`<> Code ↓`](..)<br/>
  * _MSO-Scripts_\\`TraceFileDiskIO Start`<br/>
  _Launch the app. Exercise the code._
  * _MSO-Scripts_\\`TraceFileDiskIO Stop`
  * _MSO-Scripts_\\`TraceFileDiskIO View`

  List all options:
  * _MSO-Scripts_\\`TraceFileDiskIO -?`

### <u>Screen Shots</u> ###
**File I/O Timeline**<br/>
![WPA: File I/O application-level interaction with disk-like devices, organized by timeline.](https://github.com/microsoft/MSO-Scripts/assets/48113725/fd35d695-1fae-4cfb-9d72-f87726e2b9b4)<br/>
WPA: File I/O application-level interaction with disk-like devices, organized by timeline.

> **<u>Legend</u>**<br/>
> **File Name:** The path of each file accessed.<br/>
> **Event Type:** Create, Read, Write, QueryInfo, SetInfo, Flush, Close, Delete, ...<br/>
> **Count:** The number of File I/O events.<br/>
> **Size:** The amount of data transferred.<br/>
> **Stack:** The execution call stack of the operation.

<br/>

**Disk I/O Timeline**<br/>
![WPA: Disk I/O hardware-level interaction with disk-like devices, organized by timeline.](https://github.com/microsoft/MSO-Scripts/assets/48113725/d0c53b37-d274-44f9-8bfd-94643850591d)<br/>
WPA: Disk I/O hardware-level interaction with disk-like devices, organized by timeline.

> **<u>Legend</u>**<br/>
> **I/O Type:** Read, Write or Flush<br/>
> **I/O Init Stack:** The application's execution stack which initiated the I/O for that file.<br/>
> **Count:** The number of Disk I/O operations.<br/>
> **Size:** The amount of data transferred.<br/>
> **I/O Time:** The total time from initiation to completion, including queueing time.<br/>
> **Disk Service Time:** The estimated time for completion based on IRP (I/O Request Packet) timestamps.<br/>
> **Complete Time:** The time at which the IRP processing completed.<br/>
> **Priority:** High, Normal, Low, Very Low

<br/>

**<u>LEARN MORE: File and Disk I/O</u>**
* [Windows File System I/O](https://learn.microsoft.com/en-us/windows/win32/fileio/input-and-output--i-o-)
* [Disk and File I/O performance with ETW traces: Preliminary notes](https://devblogs.microsoft.com/oldnewthing/20201125-00/?p=104480)
* [Disk and File I/O performance with ETW traces: Why is 'System' doing so much stuff?](https://devblogs.microsoft.com/oldnewthing/20201126-00/?p=104488)
* [Disk and File I/O performance with ETW traces: Miscellany](https://devblogs.microsoft.com/oldnewthing/20201127-00/?p=104492)
* [Improve app performance by reducing the use of memory and disk space](https://learn.microsoft.com/en-us/windows/apps/performance/disk-memory)
* [Video: Defrag Tools: #44 - WPT - DiskIO Analysis](https://learn.microsoft.com/en-us/shows/defrag-tools/44-wpt-diskio-analysis)
* [Video: Defrag Tools: #45 - WPT - File & Registry Analysis](https://learn.microsoft.com/en-us/shows/defrag-tools/45-wpt-file-registry-analysis)

<br/>

### Minifilters ###
This script also captures _minifilter_ activity.

A minifilter driver is a file system filter that intercepts and processes file system action requests. By intercepting the requests before/after they reach the intended target, the filter driver can extend or replace the functionality of the file system. Examples of file system filter drivers include: anti-virus, backup agents, and encryption/decryption products.

Since minifilters run code on most file I/O, their performance can significantly affect applications and the end-user experience. An ambitious (or poorly implemented) minifilter can slow the computer.

Tracing minifilter activity can add overhead and substantially increase the size of the trace file.<br/>
To disable its capture: `TraceFileDiskIO Start -Lean` 

**MiniFilter Delays**
![MiniFilter Delays](https://github.com/microsoft/MSO-Scripts/assets/48113725/4b4c728d-5954-4456-9261-b2e99255ec3d)<br/>
WPA: Chart/Table of MiniFilter Delays with Call Stack

<br/>

**<u>LEARN MORE: Minifilters</u>**
* [About File System Filter Drivers](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/about-file-system-filter-drivers)
* [Minifilter Diagnostics](https://learn.microsoft.com/en-us/windows-hardware/test/assessments/minifilter-diagnostics)
* [Filter Manager Concepts](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/filter-manager-concepts)
* [What is WofCompressedData (Wof.sys)?](https://devblogs.microsoft.com/oldnewthing/20190618-00/?p=102597)
* [Big List of Minifilters](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/allocated-altitudes)
* [Video: Defrag Tools: #47 - WPT - MiniFilter Analysis](https://learn.microsoft.com/en-us/shows/defrag-tools/47-wpt-minifilter-analysis)
* [Video: Defrag Tools: #46 - WPT - Driver Analysis](https://learn.microsoft.com/en-us/shows/defrag-tools/46-wpt-driver-analysis)
