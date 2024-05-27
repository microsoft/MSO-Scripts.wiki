

### <u>Short Story</u> ###
> https://sysinternals.com/downloads/process-explorer
> https://learn.microsoft.com/en-us/windows/win32/memory/page-state

NOTE: Because of how Virtual Memory works, memory allocation via the Windows Heap or VirtualAlloc is only indirectly related to RAM usage, which can be traced independently. `LINK`

### <u>Quick Start</u> ###
* Download and unzip [MSO-Scripts](../archive/refs/heads/main.zip).
* _MSO-Scripts_\\`TraceHeap Start <options>`<br/>
  <u>options</u>:<br/>
  ◦ Trace a currently running process: `-ProcessId <PID>`<br/>
  ◦ Trace a process at launch: `-EXE <Name>.exe`<br/>
  ◦ Trace multiple processes:  `-EXE <Name1>.exe,<Name2>.exe,...`<br/>
  ◦ Trace VirtualAlloc of all processes: `-Lean`

    _Exercise the code._
* _MSO-Scripts_\\`TraceHeap Stop`
* _MSO-Scripts_\\`TraceHeap View`

    _To trace via Heap Snapshots **`LINK`**, add the `-Snap` switch to each of the commands above._

List all options:
* _MSO-Scripts_\\`TraceHeap -?`

NOTE: `TraceHeapEx` works the same way as `TraceHeap`, but it also traces [Windows Handles](https://github.com/microsoft/MSO-Scripts/wiki/Handles).

### The Long Story ###
Most applications use the [Windows Heap Manager](https://learn.microsoft.com/en-us/windows/win32/memory/heap-functions) to allocate and manage memory.
The Heap Manager acquires blocks of Virtual Memory via the base Windows allocator, [VirtualAlloc](https://learn.microsoft.com/en-us/windows/win32/memory/allocating-virtual-memory), to subdivide and distribute.

There are two different ETW providers for tracing the Windows Heap Manager: Heap Tracing and Heap Snapshots<br/>
There is also an ETW provider for tracing the base allocator VirtualAlloc.

> [!NOTE]
> Because of the way Virtual Memory works, RAM usage is only indirectly related to the _memory_ allocated by HeapAlloc / VirtualAlloc.<br/>
> RAM usage is measured and traced as _Working Set_ or _Reference Set_. &nbsp; See: `TraceMemory` `[LINK]`

### 1. Heap Tracing ###

### 2. Heap Snapshots ###
Imagine the Windows Heap keeping a database of all outstanding (unfreed) allocations: size, allocation call stack, etc.<br/>
Each HeapAlloc goes into the database. Each HeapFree gets removed from the database.

Imagine also that you can snapshot that Heap database: You get multiple views of all outstanding Heap allocations at specific points in time.<br/>
Some of those allocations may be leaks, since they're not (yet) freed...

<u>Capture Heap Snapshots of a running process</u>:
* _MSO-Scripts_\\`TraceHeap Start -Snap -ProcessId <PID>`<br/>
  _Exercise the code._
* _MSO-Scripts_\\`TraceHeap Stop -Snap`
* _MSO-Scripts_\\`TraceHeap View -Snap` &nbsp; _Launches WPA._

<u>Capture Heap Snapshots of a process as it launches</u>:
* _MSO-Scripts_\\`TraceHeap Start -Snap -EXE <Name>.exe`<br/>
  _Exercise the code._
* _MSO-Scripts_\\`TraceHeap Stop -Snap -WPA` &nbsp; _Also launches WPA._

> [!Tip] 
> Heap Snapshots will be captured every 5 seconds, or every 5 minutes for long-running traces if you add the `-Lean` switch to the Start command.

<u>Diff two Snapshots ("Instances") in WPA</u>:
* Select two rows from different "Instances."
* Right-click a selected row and choose: Diff
* Scroll down to find a Difference table of the two Heap Snapshots.

[IMAGE]<br/>
Diff of 2 Heap Snapshots in WPA

### 3. Heap Sampling (VirtualAlloc) ###


> [!TIP]
> `TEST THIS`<br/>
> The Office Heap Allocator (a Windows Heap wrapper) has an optimization to ignore HeapFree when shutting down.<br/>
> If this optimization will get in the way of your analysis, you can disable it with a registry value:<br/>
> HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Common ! DisableMsoHeapInfo=3 [REG_DWORD]<br\><br/>
> OR run: `reg add HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Common /v DisableMsoHeapInfo /t REG_DWORD /d 3 /f`

> https://learn.microsoft.com/en-us/previous-versions/windows/desktop/xperf/exploring-process-heaps-using-windows-performance-analyzer
