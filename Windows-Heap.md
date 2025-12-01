### <u>The Short Story</u> ###
Several tools measure amount of _memory_ currently in use within Windows and its applications, mainly:<br/>
Task Manager, [Process Explorer](https://sysinternals.com/downloads/process-explorer), and [VMMap](https://sysinternals.com/downloads/vmmap)

Exposing the _source_ of that memory usage requires runtime tracing via ETW (Event Tracing for Windows).

Here we provide three different ways to trace Virtual Memory allocations via the [Windows Heap Manager](https://techcommunity.microsoft.com/t5/ask-the-performance-team/what-a-heap-of-part-one/ba-p/372424) as well as the Windows base memory allocator, [VirtualAlloc](https://learn.microsoft.com/en-us/windows/win32/memory/allocating-virtual-memory).
1. **Windows Heap Tracing** by process (highly detailed, high overhead)
2. **Windows Heap Snapshots** by process
3. **Heap 'Sampling'**: Trace VirtualAlloc across the system

### <u>Quick Start</u> ###
**Windows Heap Tracing**
* Either download and unzip [a recent Release](../releases), or clone the Repository: [`<> Code ↓`](..)<br/>
* _MSO-Scripts_\\`TraceHeap Start <options>`<br/>
  <u>options</u>:<br/>
  ◦ Trace a currently running process: `-ProcessId <PID>`<br/>
  ◦ Trace a process at launch: `-EXE <Name>.exe`<br/>
  ◦ Trace multiple processes at launch: `-EXE <Name1>.exe,<Name2>.exe,...`<br/>

    _Exercise the code._
* _MSO-Scripts_\\`TraceHeap Stop`
* _MSO-Scripts_\\`TraceHeap View`

    _To trace and analyze via [Heap Snapshots](#Snapshots), add the `-Snap` switch to each of the commands above._

List all options:
* _MSO-Scripts_\\`TraceHeap -?`

> [!NOTE]
> `TraceHeapEx` works the same way as `TraceHeap`, but it also traces [Windows Handles](https://github.com/microsoft/MSO-Scripts/wiki/Handles), with no -Snap option.

> [!IMPORTANT]
> If the PowerShell script does not run, you can instead run the Batch script: _MSO-Scripts_\\`TraceHeap.BAT ...`<br/>
> See: [What if I can't run PowerShell scripts in my environment?](Frequently-Asked-Questions#policy)

<br/>

### <u>The Long Story</u> ###
Most applications use the [Windows Heap Manager](https://learn.microsoft.com/en-us/windows/win32/memory/heap-functions) to allocate and manage memory.
The Heap Manager acquires blocks of Virtual Memory via the base Windows allocator, [VirtualAlloc](https://learn.microsoft.com/en-us/windows/win32/memory/allocating-virtual-memory), to subdivide and distribute to the app/process.

Standard C / C++ allocators (new, malloc, etc.) use the Windows Heap. In fact, ALL memory allocations within Windows applications will go through either the Windows Heap or ultimately through VirtualAlloc.

There are two different ETW providers for tracing the Windows Heap Manager: Heap Tracing and Heap Snapshots<br/>
There is also an ETW provider for tracing the base allocator VirtualAlloc.

> [!IMPORTANT]
> Because of the way [Virtual Memory](https://learn.microsoft.com/en-us/windows/win32/memory/virtual-address-space-and-physical-storage) works, RAM usage is only indirectly related to the _memory_ (address space) allocated through HeapAlloc and VirtualAlloc.
> Actual RAM usage is measured and traced as [_Working Set_](https://learn.microsoft.com/en-us/windows/win32/memory/working-set) or [_Reference Set_](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpa-reference-set) or [_Resident Set_](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/memory-footprint-optimization-exercise-1#:~:text=Resident%20Sets%20provide%20a%20holistic%20and%20instantaneous%20snapshot).<br/>
> Do read through the [Windows Memory Cheat Sheet](Windows-Memory-Cheat-Sheet), then see: [`TraceMemory`](Reference-Set)

<a name="HeapTracing" />

### 1. Windows Heap Tracing ###
The most detailed view of Windows Heap activity is to record every single allocation and free.
* Chart the rise and fall of Heap memory usage.
* Separately track outstanding allocations vs. freed allocations.
* Expose the code responsible for each allocation via stackwalk.

<u>Trace the Windows Heap activity of a running process</u>:
* _MSO-Scripts_\\`TraceHeap Start -ProcessId <PID>` &nbsp; _Get the Process ID (PID) from Task Manager or Process Explorer._<br/>
  _Exercise the code._
* _MSO-Scripts_\\`TraceHeap Stop`
* _MSO-Scripts_\\`TraceHeap View` &nbsp; _Launches WPA._

<u>Trace the Windows Heap activity of a process as it launches</u>:
* _MSO-Scripts_\\`TraceHeap Start -EXE <Name>.exe`<br/>
  _Launch the app._
* _MSO-Scripts_\\`TraceHeap Stop -WPA` &nbsp; _Also launches WPA._

> [!CAUTION]
> This mode of tracing is quite expensive, so you must specify which process(es) to target.<br/>
> _Do not use this mode to trace for more than a minute or two._<br/>
> _Or run with `Start -Loop ...` to capture only the last few minutes of activity._

<br/>

**Screenshot: Heap Tracing**

![Heap Size Chart and Table](https://github.com/microsoft/MSO-Scripts/assets/48113725/716ef641-0c1d-4420-ae92-38581cedc967)<br/>
The Heap Chart/Table answers the question: What code is allocating memory via Windows Heap!?

> **<u>Legend</u>**<br/>
> **Type:** AIFI = "Allocated In, Freed Inside the trace",<br/>
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;AIFO = "Allocated In, Freed Outside the trace" (any leaks would be included here), etc.<br/>
> **Lifetime:** Time elapsed from HeapAlloc to HeapFree (or end of trace).<br/>
> **Count<sub> Sum </sub>:** Total count of all Windows Heap allocations logged in that part of the trace.<br/>
> **Size<sub> Sum </sub>:** Sum-total size of all Windows Heap allocations (the heap churn) in that part of the trace.<br/>
> **Count<sub> Peak Outstanding </sub>:** Total count of unfreed Windows Heap allocations at the highest point, with time stamp.<br/>
> **Size<sub> Peak Outstanding </sub>:** Total size of unfreed Windows Heap allocations at the highest point, with time stamp.

**See Also**
* [Exploring Process Heaps using WPA](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/xperf/exploring-process-heaps-using-windows-performance-analyzer)
* [Understanding heap data using Windows Performance Analyzer (Video)](https://www.youtube.com/watch?v=ufwRgqZEK7E) (_Microsoft Build 2011_)

<br/>

<a name="Snapshots" />

### 2. Windows Heap Snapshots ###
Imagine the Windows Heap keeping a database of all outstanding (unfreed) allocations:<br/>
address, size, allocation stack walk, etc.<br/>
Each HeapAlloc goes into the database. Each HeapFree gets removed from the database.

Imagine also that you can snapshot that Heap database: You get a view of all outstanding Heap allocations at specific points in time.
Some of those allocations (in the final snapshot) may be _leaks_, since they're not yet freed...

And finally, imagine that you can take a _Diff_ (difference) of two Heap Snapshots, revealing which allocations were added or removed during the interval between them.

<u>Capture Heap Snapshots of a running process</u>:
* _MSO-Scripts_\\`TraceHeap Start -Snap -ProcessId <PID>` &nbsp; _Get the Process ID (PID) from Task Manager or Process Explorer._<br/>
  _Exercise the code._
* _MSO-Scripts_\\`TraceHeap Stop -Snap`
* _MSO-Scripts_\\`TraceHeap View -Snap` &nbsp; _Launches WPA._

<u>Capture Heap Snapshots of a process as it launches</u>:
* _MSO-Scripts_\\`TraceHeap Start -Snap -EXE <Name>.exe`<br/>
  _Launch the app._
* _MSO-Scripts_\\`TraceHeap Stop -Snap -WPA` &nbsp; _Also launches WPA._

> [!Tip] 
> Heap Snapshots will be captured every 5 seconds, or every 5 minutes for long-running traces using -Lean:<br/>
> &nbsp; _MSO-Scripts_\\`TraceHeap Start -Snap -Lean ...`

> [!Note]
> You can enable _multiple process names_ to track heap allocations at app launch:<br/>
> &nbsp; _MSO-Scripts_\\`TraceHeap Start -Snap -EXE <Name1>.exe,<Name2>.exe,...`<br/>
> With the -EXE switch, TraceHeap will (optionally) wait for a process with one of those names to launch.
> It will then use the new Process ID (PID) to further configure periodic snapshot capture for that process (every 5 sec. or 5 min.).
> _Snapshot capture can be configured _only_ via PID._<br/>
> You can manually configure snapshot capture _per process_ using these commands:<br/>
> &nbsp; One-shot: `WPR -SingleSnapshot Heap <PIDs> -InstanceName MSO-Trace-Heap#Snap`<br/>
> &nbsp; Periodic: `WPR -EnablePeriodicSnapshot Heap <Interval_in_Sec> <PIDs> -InstanceName MSO-Trace-Heap#Snap`<br/>
> When tracing ends, a final snapshot is captured for each tracked process: _MSO-Scripts_\\`TraceHeap Stop -Snap`

> [!Warning]
> Capturing Windows Heap Snapshots of a running process using `-ProcessId <PID>` appears to be **incompatible with Office apps which use [Click-to-Run virtualization](https://support.microsoft.com/en-us/office/office-2010-click-to-run-introduction-c6205d37-b00d-4f99-91bb-c37a1d78b21b)**, causing them to immediately hang. Instead, trace app launch and beyond using the trace-by-name option: `-EXE <Name>.exe`<br/>
> To determine if your version of Office uses Click-to-Run:
> * Launch Excel
> * File > Account
> * Find: About Excel / Version #### (Build #####.##### **Click-to-Run**)

**How to _Diff_ two Heap Snapshots in WPA:**
* Select two rows from different snapshots (see the 'Instance' column).
* Right-click a selected row and choose: Diff View
* Scroll down to find a Difference table of the two Heap Snapshots.

**Screenshot: Heap Snapshot Diff**

![Heap Snapshot](https://github.com/microsoft/MSO-Scripts/assets/48113725/db261617-7874-4df2-b10a-ab35b064d56a)<br/>
Diff (difference) of 2 Heap Snapshots in WPA: Which allocations were added and which were removed between the snapshots?

**See also:** [Record a Heap Snapshot](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/record-heap-snapshot)

<br/>

<a name="VirtualAlloc" />

### 3. Heap Sampling (VirtualAlloc) ###
Imagine a low overhead way to "sample" the growth of the Windows Heap within a process:
Every heap allocation has a chance of being sampled, proportional to the size of the allocation.

As the Windows Heap grows, it requests blocks of Virtual Memory via [VirtualAlloc](https://learn.microsoft.com/en-us/windows/win32/memory/allocating-virtual-memory) which it can then subdivide for allocation.
(When the requested size of a Heap allocation is greater than 64 KB, it goes directly to VirtualAlloc.)
Thus tracing VirtualAlloc effectively samples the growth of the Windows Heap.

<u>Capture VirtualAlloc activity of all running processes</u>:
* _MSO-Scripts_\\`TraceHeap Start -Lean`<br/>
    _Exercise the code._
* _MSO-Scripts_\\`TraceHeap Stop`
* _MSO-Scripts_\\`TraceHeap View -Lean`<br/>
  _In the 'Commit Stack Tag' column find "Windows Heap". (This requires using the -Lean switch with the View command.)_

**Screenshot: Tracing VirtualAlloc**

![VirtualAlloc Chart/Table](https://github.com/microsoft/MSO-Scripts/assets/48113725/07e79aba-9ab6-4352-a507-832b8d9aceab)<br/>
The VirtualAlloc Chart/Table: What code is allocating memory via VirtualAlloc by way of the Windows Heap, etc.? 

> **<u>Legend</u>**<br/>
> **Type:** AIFI = "Allocated In, Freed Inside the trace",<br/>
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;AIFO = "Allocated In, Freed Outside the trace" (any leaks would be included here), etc.<br/>
> **Commit Stack Tag:** With `View -Lean`: it's the allocation origin (Windows Heap, VirtualAlloc _directly_, GDI, ...),<br/>
else it's the thread type.<br/>
> **Commit Stack:** Execution stack which used VirtualAlloc to allocated [committed virtual memory](https://web.archive.org/web/20200117163439/http://blogs.microsoft.co.il/sasha/2016/01/05/windows-process-memory-usage-demystified/).<br/>
> **Count<sub> Sum </sub>:** Total count of all virtual memory allocations logged in that part of the trace.<br/>
> **Size<sub> Sum </sub>:** Sum-total size of all virtual memory allocations (the memory churn) in that part of the trace.<br/>
> **Count<sub> Peak Outstanding </sub>:** Total count of unfreed virtual memory allocations at the highest point, with time stamp.<br/>
> **Size<sub> Peak Outstanding </sub>:** Total size of unfreed virtual memory allocations at the highest point, with time stamp.<br/>
> **Impacting Size<sub> Sum </sub>:** Difference between the (outstanding) allocation size at end minus at the start of the trace (or of the current zoom window).<br/>

> [!NOTE]
> All virtual address space of a process is in [one of three states](https://learn.microsoft.com/en-us/windows/win32/memory/page-state): Committed, Reserved, Free<br/>
> The term "Commit" in this WPA table is shorthand for ["Commit Charge"](https://en.wikipedia.org/wiki/Commit_charge), which is the virtual address space which has been allocated as _Committed_ and is _charged to_ (or _backed by_) the system pagefile.
> This generally refers to dynamic allocations via VirtualAlloc (including the Windows Heap), not to the virtual address space occupied by file-backed objects such as modules or memory-mapped files.<br/>
> See: [Commit Charge vs. Committed Address Space](Reference-Set#commit)

### <u>See Also</u> ###
* [Expose Heap Memory Activity on Windows with TraceHeap (MSO-Scripts)](https://www.youtube.com/watch?v=V_rMG_HTZyM) _Video_
- [Recording for Heap Analysis (Heap Tracing)](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/recording-for-heap-analysis)
* [Record a Heap Snapshot](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/record-heap-snapshot)
- [Track Process Memory Allocations (VirtualAlloc &amp; HeapAlloc)](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/memory-footprint-optimization-exercise-2)
* [Improve app performance by reducing the use of memory and disk space](https://learn.microsoft.com/en-us/windows/apps/performance/disk-memory)
- [Pool - Memory Analysis: Defrag Tools #48](https://learn.microsoft.com/en-us/shows/defrag-tools/48-wpt-memory-analysis-pool) _Video_
* [VirtualAlloc - Memory Analysis: Defrag Tools #49](https://learn.microsoft.com/en-us/shows/defrag-tools/49-wpt-memory-analysis-virtualalloc) _Video_
- [WPT Memory Analysis: Heap - Defrag Tools #50](https://learn.microsoft.com/en-us/shows/defrag-tools/50-wpt-memory-analysis-heap) _Video_
* [Memory Footprint and Leaks: Defrag Tools #154](https://learn.microsoft.com/en-us/shows/defrag-tools/154-memory-footprint-leaks) _Video_

<br/>

> [![MSO-Scripts: Windows Heap Memory Tracing](https://i.ytimg.com/vi/V_rMG_HTZyM/mqdefault.jpg)](https://www.youtube.com/watch?v=V_rMG_HTZyM&list=PLK7x5non_QDrnObIXO2l7r-mhoxmQeRXx&index=4)<br/>
> &nbsp; &nbsp; **MSO-Scripts: Windows Heap Memory Tracing** (_Video Link_)