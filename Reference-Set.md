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
**Working Set** is the RAM currently in use by each process, according to the Windows Memory Manager.<br/>
This value can rise and fall depending on application behavior and system-wide demands for RAM (_memory pressure_).<br/>
This value is measure by several tools: Task Manager, Process Explorer, VMMap

**Reference Set** is an accounting of RAM usage by each process over a time interval.<br/>
It is different from Working Set in several ways:
* It is not affected by working set "trimming" (paging out due to memory pressure).
* It may attribute Windows OS memory usage to the process which initiated its use.
* It is unique to the Windows Performance Analyzer (WPA) as it analyzes ETW memory traces.

> See also:
> * [Working Set](https://learn.microsoft.com/en-us/windows/win32/memory/working-set)<br/>
> * [Reference Set](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpa-reference-set)<br/>
