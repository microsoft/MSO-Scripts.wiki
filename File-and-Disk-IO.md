Which apps are keeping that disk busy? What are they doing?<br/>
Does your app do efficient or chatty I/O?<br/>
What code is responsible?<br/>
Or is it the virus scanner!?

### <u>Short Story</u> ###
**File I/O:** Higher / application-level interaction with disk devices and \\\\UNC paths.<br/>
**Disk I/O:** Lower / hardware-level interaction with disk devices.<br/>
**Minifilter:** A Windows I/O filter driver for intercepting and processing File I/O (used by virus scanners, etc).

### <u>Quick Start</u> ###
  * Download and unzip [MSO-Scripts](../archive/refs/heads/main.zip).<br/>
  * _MSO-Scripts_\\`TraceFileDiskIO Start`<br/>
  _Launch the app. Exercise the code._
  * _MSO-Scripts_\\`TraceFileDiskIO Stop`
  * _MSO-Scripts_\\`TraceFileDiskIO View`

  List all options:
  * _MSO-Scripts_\\`TraceFileDiskIO -?`

### <u>Long Story</u> ###

**<u>LEARN MORE</u>**
* [Disk and File I/O performance with ETW traces: Preliminary notes](https://devblogs.microsoft.com/oldnewthing/20201125-00/?p=104480)
* [Disk and File I/O performance with ETW traces: Why is 'System' doing so much stuff?](https://devblogs.microsoft.com/oldnewthing/20201126-00/?p=104488)
* [Disk and File I/O performance with ETW traces: Miscellany](https://devblogs.microsoft.com/oldnewthing/20201127-00/?p=104492)
* [Video: Defrag Tools: #44 - WPT - DiskIO Analysis](https://learn.microsoft.com/en-us/shows/defrag-tools/44-wpt-diskio-analysis)
* [Video: Defrag Tools: #45 - WPT - File & Registry Analysis](https://learn.microsoft.com/en-us/shows/defrag-tools/45-wpt-file-registry-analysis)

### Minifilters ###
This script also captures _minifilter_ activity.

A minifilter driver is a file system filter that intercepts and processes file system action requests. By intercepting the requests before/after they reach the intended target, the filter driver can extend or replace the functionality of the file system. Examples of file system filter drivers include: anti-virus, backup agents, and encryption/decryption products.

Since minifilters run code on most file I/O, their performance can significantly affect applications and the end-user experience. An ambitious (or poorly implemented) minifilter can slow the computer.

Minifilter activity can also substantially increase the size of the trace. To disable its capture: `TraceFileDiskIO Start -Lean` 

**<u>LEARN MORE</u>**
* [About File System Filter Drivers](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/about-file-system-filter-drivers)
* [Minifilter Diagnostics](https://learn.microsoft.com/en-us/windows-hardware/test/assessments/minifilter-diagnostics)
* [Filter Manager Concepts](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/filter-manager-concepts)
* [List of Minifilters](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/allocated-altitudes)
* [Video: Defrag Tools: #47 - WPT - MiniFilter Analysis](https://learn.microsoft.com/en-us/shows/defrag-tools/47-wpt-minifilter-analysis)
* [Video: Defrag Tools: #46 - WPT - Driver Analysis](https://learn.microsoft.com/en-us/shows/defrag-tools/46-wpt-driver-analysis)
