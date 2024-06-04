### <u>The Short Story</u> ###

### <u>Quick Start</u> ###
  * Download and unzip [MSO-Scripts](../archive/refs/heads/main.zip).<br/>
  _Close as many applications as possible._<br/>
  * _MSO-Scripts_\\`TraceMemory Start <option>`<br/>
  _Exercise the code._
  * _MSO-Scripts_\\`TraceMemory Stop`
  * _MSO-Scripts_\\`TraceMemory View <option>`<br/>
    <u>option</u>:<br/>
    `-Lean:` RAM page-in events (ReferenceSet), no stackwalk<br/>
    `-Lite:` VirtualAlloc (Private Commit-Charge), with stackwalk<br/>
    `-Sample:` Capture memory stats per process every ½ second<br/>
    &nbsp; _`None:`_ All of the above, with stackwalk.<br/>

  List all options:
  * _MSO-Scripts_\\`TraceMemory -?`

### <u>The Long Story</u> ###
#### Measuring RAM Usage ####
**Working Set** is the RAM currently in use by each process, according to the Windows Memory Manager.<br/>
This value can rise and fall depending on application behavior and system-wide demands for RAM (_memory pressure_).<br/>
This value is measure by several tools: Task Manager, Process Explorer, VMMap, ETW/WPA Memory Samples

**Reference Set** is an accounting of RAM usage by each process over a time interval.<br/>
It is different from Working Set in several ways:
* It is not affected by working set "trimming" (paging out, usually due to memory pressure).
* It may attribute Windows OS memory usage to the process which initiated its use.
* It is unique to the Windows Performance Analyzer (WPA) as it analyzes ETW memory traces.

> See also:
> * [Working Set](https://learn.microsoft.com/en-us/windows/win32/memory/working-set)<br/>
> * [Reference Set](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpa-reference-set)<br/>

#### Windows Memory Sharing ####
When code modules or data files are loaded by multiple processes, the RAM containing the code/data may be shared across the processes.

**Reference Set** (WPA only)<br/>
<u>SystemView</u>: RAM shared across processes is attributed only to the first process to access it within the trace.<br/>
<u>Process View</u>: Whether RAM is shared across processes is not considered. If the RAM is accessed/paged-in, it counts.<br/>

**Working Set (WS)**<br/>
<u>Private WS</u>: RAM associated with Committed Virtual Memory which CANNOT be shared across processes, such as Heap, Stack, etc.<br/>
<u>Shareable WS</u>: RAM associated with  Committed Virtual Memory which CAN be shared across processes, such as code, read-only data, [File-backed Sections](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/file-backed-and-page-file-backed-sections), etc.<br/>
<u>Shared WS</u>: The subset of Shareable WS which IS actually shared across at two or more processes.<br/>
<u>Shared Commit</u> (ie. Shareable Commit-Charge): The subset of the Committed Virtual Memory which consists of [Pagefile-backed Sections](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/file-backed-and-page-file-backed-sections). (This memory can be shared across processes. Any system-wide summation should avoid double-counting.)<br/>
<u>Total Commit</u> (ie. Total Commit-Charge): The subset of the Committed Virtual Memory which is backed by the system pagefile, such as Heap, Stack, as well as Pagefile-backed Sections. Conceptually this is the same as Private WS + Shared Commit-Charge.<br/>

