## <u>The Short Story</u> ##
When a Windows process allocates _memory_, that amount of Virtual Address Space is [_committed_](https://learn.microsoft.com/en-us/windows/win32/memory/page-state#:~:text=committed%20page) (a bookkeeping event), but RAM is not assigned until the memory is accessed (read/written).  For example, when a module is loaded, its code is not loaded into RAM and attached to the process (_paged-in_) until it is actually executed.

Thus, Virtual Address Space is _allocated_, but Virtualized RAM is _demand-paged-in_ as it is accessed (read/written).

Here we focus mostly on tracing RAM usage as its corresponding code/data is paged-in on demand.

> [!TIP]
> Please review the [Windows Memory Cheat Sheet](Windows-Memory-Cheat-Sheet) to better understand the various categories of _Memory_ in Windows.

<br/>

## <u>Quick Start</u> ##
  * Either download and unzip [a recent Release](../releases), or clone the Repository: [`<> Code ↓`](..)

    _Close as many applications as possible._<br/>
  * _MSO-Scripts_\\`TraceMemory Start <option>`

    _Exercise the code._
  * _MSO-Scripts_\\`TraceMemory Stop <option>`
  * _MSO-Scripts_\\`TraceMemory View <option> [-FastSym]`<br/>
    **<u>\<option\></u>**<br/>
    `-Lean:` &nbsp; RAM page-in events (ReferenceSet), no stackwalk<br/>
    `-Lite:` &nbsp; VirtualAlloc (Private Commit Charge), with stackwalk<br/>
    `-Stats:` Capture [Memory Stats](#stats) per process every ½ second<br/>
    `-Snap:` &nbsp; Capture a [Resident Set](#resident) memory snapshot<br/>
    &nbsp; _`None:` &nbsp;_ All of the above, with stackwalk.<br/>

  Note that `Stop` and `View` commands can be combined using -WPA:
  * _MSO-Scripts_\\`TraceMemory Stop <option> -WPA [-FastSym]`

  List all options:
  * _MSO-Scripts_\\`TraceMemory -?`

> [!IMPORTANT]
> If the PowerShell script does not run, you can instead run the Batch script: _MSO-Scripts_\\`TraceMemory.BAT ...`<br/>
> See: [What if I can't run PowerShell scripts in my environment?](Frequently-Asked-Questions#policy)

<br/>

> [![MSO-Scripts: Tracing RAM Usage](https://i.ytimg.com/vi/Cu9Av6QB7HA/mqdefault.jpg)](https://www.youtube.com/watch?v=Cu9Av6QB7HA&list=PLK7x5non_QDrnObIXO2l7r-mhoxmQeRXx&index=5)<br/>
> &nbsp; &nbsp; &nbsp; **MSO-Scripts: Tracing RAM Usage** (_Video Link_)

<br/>

## <u>The Long Story</u> ##
### Measuring RAM Usage ###
The most common ways to measure RAM usage in Windows are [Working Set](https://learn.microsoft.com/en-us/windows/win32/memory/working-set), [Reference Set](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpa-reference-set), and also [Resident Set](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/memory-footprint-optimization-exercise-1#step-4-interpret-resident-set-data-using-wpa):

**Working Set** is a snapshot of the RAM currently in use by each process, according to the Windows Memory Manager.<br/>
* This value can rise and fall depending on application behavior and system-wide demands for physical RAM (_trimming due to memory pressure_).<br/>
* Working Set is measured by any of these tools: Task Manager, [Process Explorer](https://sysinternals.com/downloads/Process-Explorer), [VMMap](https://sysinternals.com/downloads/VMMap), [ETW/WPA Memory Stats](#stats)

**Reference Set** is an accounting of RAM usage by each process over a time interval.<br/>
It is different from Working Set in several ways:
* It is unique to the Windows Performance Analyzer (WPA) as it analyzes ETW memory traces.
* It is not affected by working set "trimming" (paging out, usually due to memory pressure).
* It may attribute Windows OS Kernel memory usage to the process which initiated its use.
* Since it is based on memory paging events, it can be attributed to running code via stackwalk.

**Resident Set** is a snapshot which accounts for RAM usage of the entire system at once.
* It is [captured via ETW](#resident) as a single event at the end of the trace.
* See also: [RAMMap](https://sysinternals.com/downloads/RAMMap)

<br/>

<a name="Sharing" />

### Windows Memory Sharing ###
When code modules or data files are loaded by multiple processes, the RAM containing the code/data may be shared across the processes.

**Reference Set** (WPA only)<br/>
* <u>System View</u>: RAM shared across processes is attributed only to the first process to access it within the trace.<br/>
* <u>Process View</u>: Whether RAM is shared across processes is not considered. It counts toward all processes which access/page-in the RAM.<br/>
(Use WPA's [View Editor](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/view-editor) to choose whether the System View or Process View columns are enabled.)

**Working Set (WS)**<br/>
* <u>Private WS</u>: RAM associated with Committed Virtual Memory which CANNOT be shared across processes, such as Heap, Stack, etc.<br/>
* <u>Shareable WS</u>: RAM associated with  Committed Virtual Memory which CAN be shared across processes, such as code, read-only data, [File-backed Sections](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/file-backed-and-page-file-backed-sections), etc.<br/>
* <u>Shared WS</u>: The subset of Shareable WS which IS actually shared across two or more processes.<br/>

**Commit Charge**<br/>
The Commit Charge is not a measure of RAM usage but a measure of Committed Virtual Address Space charged to (backed by) the [system pagefile](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/introduction-to-the-page-file#system-committed-memory).
* <u>Shared Commit</u> (ie. _Shareable Commit Charge_): The subset of the Committed Virtual Memory which consists of [Pagefile-backed Sections](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/file-backed-and-page-file-backed-sections). (This memory can be shared across processes by way of [a handle](https://learn.microsoft.com/en-us/windows/win32/memory/creating-a-file-mapping-object#:~:text=a%20handle%20to%20the%20file%20mapping%20object). Any system-wide summation should avoid double-counting.)<br/>
* <u>Total Commit</u> (ie. _Total Commit Charge_): The entire subset of the Committed Virtual Memory which is backed by the system pagefile:
  * Private Commit Charge / 'Private Bytes': VirtualAlloc, Heap, Stack, etc.
  * Shareable Commit Charge / 'Shareable': [Pagefile-backed Sections](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/file-backed-and-page-file-backed-sections)

See also:<br/>
* [Commit Charge vs. Committed Address Space](#Commit)
* [Windows Memory Cheat Sheet](https://github.com/microsoft/MSO-Scripts/wiki/Windows-Memory-Cheat-Sheet)

<br/>

## <u>Tracing and Screenshots</u> ##

<a name="reference-set" />

### Reference Set ###

Run: `TraceMemory Start [-Lean] ...`

When modules and data files are loaded into memory, they immediately occupy the address space of the entire module/file.  But RAM is consumed (paged-in) on demand, as the module/file is accessed (read, written, or executed).  _This is Reference Set._<br/>

**<u>More about Reference Set</u>**
* [Memory: RAM Usage Deep Dive](https://www.youtube.com/watch?v=Cu9Av6QB7HA) _Video_
* [How Reference Set Tracing Works](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpa-reference-set#how-reference-set-tracing-works)<br/>

<br/>

**RAM Usage - File Reference Set**

![RAM Usage - File](https://github.com/microsoft/MSO-Scripts/assets/48113725/0df25f8a-2f0d-4255-ad49-6ed822609200)<br/>
Table of RAM usage associated with file-backed Virtual Memory such as code modules and memory-mapped data files.

> <u>Legend</u><br/>
> * Page Category<br/>
>   * Image: Modules<br/>
>   * MapFile: [Memory Mapped Files](https://docs.microsoft.com/en-us/windows/win32/memory/file-mapping) &nbsp; (Pagefile-mapped Section, see above: RAM Usage - Allocated)<br/>
>   * MetaFile: Folders and Bookkeeping Structures on Disk<br/>
> * Description: File Name and Path<br/>
> * Access Stack: Stackwalk (execution path) leading to RAM being accessed and paged-in.<br/>
> * Impact Size&#x2020;: Difference in size between the end and the start of the trace (or of the current zoom window).<br/>

> **&#x2020;** See: [Windows Memory Sharing](#Sharing): **System View** and **Process View**

<br/>

**RAM Usage - Allocated / Dynamic Reference Set**

When memory is dynamically allocated, it immediately occupies the requested address space.  But RAM is consumed (paged-in) on demand, as the data is read and written.  _This is Reference Set._

![RAM Usage - Allocated](https://github.com/microsoft/MSO-Scripts/assets/48113725/cfa987f5-b977-4564-96fa-fb3052396b31)<br/>
Table of RAM usage associated with dynamically allocated Virtual Memory via HeapAlloc, VirtualAlloc, etc.

> <u>Legend</u><br/>
> * Page Category:<br/>
>   * Win32Heap: Virtual memory used by the [Windows Heap Manager](https://docs.microsoft.com/en-us/windows/win32/memory/heap-functions).<br/>
>   * VirtualAlloc: Lowest level [Windows virtual memory allocator](https://docs.microsoft.com/en-us/windows/win32/memory/allocating-virtual-memory) (generic allocations not associated with other subsystems).<br/>
>   * PagedPool: Windows Kernel memory (often associated with Registry operations).<br/>
>   * NonPagedPool: Windows Kernel memory which cannot page out (often associated with drivers).<br/>
>   * PFMappedSection: Memory [mapped against the system pagefile](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/file-backed-and-page-file-backed-sections) (with a shareable handle).<br/>
>   * User/Kernel Stack: Committed virtual memory allocated by threads for their stacks.<br/>
>   * CopyOnWrite/COW: [Writable memory which is initially shared across processes until modified](https://learn.microsoft.com/en-us/windows/win32/memory/memory-protection#copy-on-write-protection), at which point separate copies are created in RAM.<br/>
>   * PageTable: Windows bookkeeping to manage virtual memory.<br/>
> * Access Stack: Stackwalk (execution path) leading to RAM being accessed and paged-in.<br/>
> * Impact Size&#x2020;: Difference in size between the end and the start of the trace (or of the current zoom window).<br/>
> * Size<sub> Sum</sub>&#x2020; : Sum total size of acquired RAM (independent of release) &#x2013; the _memory churn._<br/>
> * Size<sub> Peak Outstanding</sub>&#x2020; : Peak size of acquired RAM, with the time stamp of the peak.

> **&#x2020;** See: [Windows Memory Sharing](#Sharing): **System View** and **Process View**<br/>
> &nbsp; The System/Process Views will differ only in these shareable memory sections (above):<br/>
> &nbsp; ◦ PFMappedSection (pagefile-backed, memory-mapped section)<br/>
> &nbsp; ◦ Prefetcher (for optimizing process launch)<br/>
> &nbsp; ◦ Driver

See also: [Reference Set: Important Column Definitions](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpa-reference-set#important-column-definitions)

> [!TIP]
> Wherever you see lots of "n/a" in the Stack column, open [the View Editor](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/view-editor) (Ctrl+E) and enable another Stack column: Access, Allocation, Impacting Stack

<br/>

<a name="ccharge" />

**Commit Charge**

The Commit Charge is the subset of the Committed Virtual Address Space which is charged to (backed by) the system pagefile.
The sum total Commit Charge across the system cannot exceed the [System Commit Charge Limit](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/introduction-to-the-page-file#system-committed-memory).

_Commit Charge, being a class of address space, is only indirectly related to RAM Usage / Reference Set._<br/>
See: [Commit Charge vs. Committed Address Space](#commit)

Run: `TraceMemory Start [-Lite] ...`

![Commit Charge Table](https://github.com/microsoft/MSO-Scripts/assets/48113725/c87eaf11-ef31-479c-9097-bd27bf0b1841)<br/>
> <u>Legend</u>
> * Commit Type:
>   * Win32 Heap - The address space of the Windows Heap.
>   * Virtual Alloc - The address space otherwise allocated through VirtualAlloc.
>   * PFMappedSection - The address space [memory-mapped against the system pagefile](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/file-backed-and-page-file-backed-sections) (with a shareable handle).
>   * Copy on Write - The address space which is shareable across processes until modified, when a separate copy is created.
> * Count/Size<sub> Sum </sub>: The sum total count and size of commit charge memory allocations (_the churn_).
> * Count/Size<sub> Peak Outstanding </sub>: The aggregate count and size of unfreed commit charge allocations at their peak, with the time stamp.
> * Commit Stack: The execution stack where the commit charge allocations occurred.
> * Impacting Size: The difference in size between the end and the start of the trace, or of the zoomed view.

<br/>

<a name="stats" />

**Memory Stats - ½ sec**

Every ½ second capture statistics on the various categories of memory usage for all processes running on the system.

Run: `TraceMemory Start [-Stats|-Lite] ...`

![Memory-Stats-Table](https://github.com/microsoft/MSO-Scripts/assets/48113725/fc031cc0-3735-4aa8-be8a-887836c93fc9)<br/>
> <u>Legend</u>
> * Process (pseudo-processes):
>   * PagedPoolWs: Paged Pool kernel memory allocator - Working Set
>   * SystemPteWS: System Page Table Entries (virtual memory bookkeeping) - Working Set
>   * SystemCacheWS: System Cache Manager - Working Set
> * Time: Timestamp of each measurement relative to the start of the trace.
> * Virtual Size: The per-process, virtual address space committed or reserved (only relevant for 32-bit processes).
> * Working Set: The amount of RAM claimed by each process (some of it may be shared across processes).
> * Private Working Set: The amount of RAM claimed by each process that cannot be shared across processes.
> * Commit: Private Commit Charge - a subset of committed virtual address space charged to (backed by) the system pagefile, _in MB._
> * Shared Commit: Shareable Commit Charge - mostly shareable, [pagefile-backed sections](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/file-backed-and-page-file-backed-sections#:~:text=page%2dfile%2dbacked%20section), _in Bytes_.

<br/>

<a name="resident" />

**Resident Set**

The Resident Set is a snapshot of how physical RAM is currently employed on the system, whether within the process'es [Working Set](https://learn.microsoft.com/en-us/windows/win32/memory/working-set) or otherwise. It is the set of memory pages that currently reside in physical memory / RAM.

Run: `TraceMemory Start [-Snap] ...`<br/>
&nbsp; &nbsp; &nbsp; &nbsp; `TraceMemory Stop`<br/>
&nbsp; &nbsp; &nbsp; &nbsp; `TraceMemory View -Snap`

![ResidentSet](https://github.com/microsoft/MSO-Scripts/assets/48113725/37183535-da32-4b3d-ae72-97b2dd6f22d2)<br/>
> <u>Legend</u>
> * **MMList**
>   * **Active:** RAM currently in use by one or more processes, or by Windows. [Working Set](https://learn.microsoft.com/en-us/windows/win32/memory/working-set)
>   * **Modified:** RAM containing modified data which awaits being written to its backing store / data file.
>   * **Standby:** RAM _not_ currently in use by a process, but containing cached code or data which may soon be (re)used.
> * **Page Category**
>   * **Image:** RAM in use to instantiate a Module (.exe/.dll) in memory.
>   * **CopyOnWriteImage:** RAM usually representing writable global data of a module _which forks a local copy when modified._
>   * **MapFile:** RAM in use by a memory section which is mapped&#x2021; against and reflects a data file on disk.
>   * **COWMapFile:** RAM in use by a memory section mapped&#x2020; against a data file on disk _which forks a copy when modified._
>   * **PFMappedSection:** RAM in use by a shareable memory section mapped&#x2021; against the system pagefile.
>   * **COWPFMappedSection:** RAM in use by a shareable memory section mapped&#x2021; against the system pagefile _which forks a copy when modified._
>   * **Win32Heap:** RAM in use within memory allocated by the Windows Heap Manager.
>   * **VirtualAlloc_PreTrace:** RAM in use by generic virtual memory allocations when the trace started.
>   * **VirtualAlloc:** RAM paged into generic virtual memory allocations as tracing proceeded.
>   * **PagedPool:** RAM in use by the OS Kernel memory manager which may page in and out.
>   * **NonPagedPool:** RAM in use by the OS Kernel memory manager which _cannot_ page out.
>   * **UserStack:** RAM in use by the thread stacks of user-mode processes.
>   * **KernelStack:** RAM in use by the thread stacks of the OS Kernel.
>   * **Prefetcher:** RAM in use by the prefetcher to load the files: WINDOWS\Prefetch\\\*.pf
>   * **MetaFile:** RAM in use for filesystem bookkeeping.
> * **Description:** The name of the loaded module or mapped file, 
> * **Page Priority:** [Priority for working set trimming](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-setprocessinformation#remarks:~:text=Memory%20priority%20helps%20to%20determine%20how%20long%20pages%20remain%20in%20the%20working%20set%20of%20a%20process%20before%20they%20are%20trimmed)
> * **Pinned:** Pinned pages of RAM cannot be trimmed / paged out.

> **&#x2021;** See: [File-Backed and Page-File-Backed Sections](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/file-backed-and-page-file-backed-sections) and [File Mapping](https://learn.microsoft.com/en-us/windows/win32/memory/file-mapping)

> [!IMPORTANT]
> For the Resident Set view to work correctly, you _must_ launch WPA with -Snap: `TraceMemory View -Snap ...`<br/>
> If launching WPA directly, the Resident Set is part of the _rundown_, so _omit_ the switch: `-cliprundown`<br/>
> More info, run: `WPA -? "Event Tracing for Windows"`

See also:
* [Interpret Resident Set Data Using WPA](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/memory-footprint-optimization-exercise-1#step-4-interpret-resident-set-data-using-wpa)
* [RAMMap](Windows-Memory-Cheat-Sheet#rammap)

<br/>

<a name="virtualalloc" />

**Virtual Allocations**

The Virtual Allocations tab tracks activity of the Windows base memory allocator, [VirtualAlloc](https://learn.microsoft.com/en-us/windows/win32/memory/allocating-virtual-memory), to fulfil dynamic allocations of committed virtual address space.

This is the same ETW data provider and WPA view as generated by the TraceHeap script.  See: [TraceHeap: Virtual Allocations](Windows-Heap#virtualalloc)

> [!TIP]
> These commands are similar in the data they collect and display:<br/>
> `TraceMemory Start -Lite` &nbsp; | &nbsp; `TraceHeap Start -Lean`<br/>
> `TraceMemory Stop  -Lite` &nbsp; | &nbsp; `TraceHeap Stop`<br/>
> `TraceMemory View  -Lite` &nbsp; | &nbsp; `TraceHeap View -Lean`<br/>
> <br/>
> The script `TraceMemory <command> -Lite` also displays memory statistics (every 500 ms) and a subset of the Commit Charge consisting of the Windows Heap / VirtualAlloc.

<br/>

___________________

<a name="commit" />

### What is "Commit"? &nbsp; Commit Charge vs. Committed Address Space ##
There is potential for confusion surrounding these two terms, as both may be referred to as "Commit."

* **Committed Address Space:** Every 4 KB page of the address space of a process will be in one of [three states](https://learn.microsoft.com/en-us/windows/win32/memory/page-state):
  * **Committed:** Allocated & accessible. Generally associated with a loaded/allocated memory object: Module/Image, Mapped File, Virtual Memory Allocation. When accessed (read/written), the corresponding data will be demand-paged-in to occupy the address space.
  * **Reserved:** Not free to allocate and cannot be accessed (until explicitly committed).
  * **Free:** Cannot be accessed, and is not associated with any memory object. Available to be committed or reserved.
* **Commit Charge:** the subset of the Committed Address Space which is charged to (backed by) the system pagefile.

> [!IMPORTANT]
> This totality of the Commit Charge across all processes cannot grow to be greater than the available [System Commit Charge Limit](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/introduction-to-the-page-file#system-committed-memory),
> which is the sum of the size of the System Pagefile(s) plus the size of usable Physical RAM.
> Else the Windows Virtual Memory Allocator will throw Out-Of-Memory errors.

<br/>

> Consider the worst case scenario for the Windows Memory Manager:<br/>
> Every committed memory region across all processes gets fully paged-in and modified (if writeable).<br/>
> Then it all gets paged-out.<br/>
> **Q:** Where does it all page-out to?<br/>
> **A:** The part of it which would page-out to the system pagefile is the **Commit Charge**: the subset of the Committed Address Space which is charged to (backed by) the System Pagefile.<br/>
> <br/>
> If the Commit Charge were to grow without bounds then eventually there could be nowhere for it to page-out to, resulting in a _blue-screen virtual memory failure._ For this reason the system-wide bookkeeping happens at allocation-time to prevent over-committing.<br/>
> <br/>
> Examples:
> * The Windows Heap constitutes part of the Commit Charge, since its virtual memory is charged to (backed by) the system pagefile.
> * The runtime code in a module is _not_ part of the Commit Charge, since its virtual memory is backed by the corresponding .exe/.dll file.
> * A [memory-mapped data file](https://learn.microsoft.com/en-us/windows/win32/memory/file-mapping) is _not_ part of the Commit Charge, since its virtual memory is backed by the corresponding data file on disk.
> * A [pagefile-backed section](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/file-backed-and-page-file-backed-sections#:~:text=page%2dfile%2dbacked%20section) constitutes part of the Commit Charge, since it is backed by the system pagefile.

<br/>

### See Also ###
- [**Windows Memory Cheat Sheet**](Windows-Memory-Cheat-Sheet)
- [Memory Footprint Optimization](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/memory-footprint-optimization)

<br/>

> [![MSO-Scripts: Tracing RAM Usage](https://i.ytimg.com/vi/Cu9Av6QB7HA/mqdefault.jpg)](https://www.youtube.com/watch?v=Cu9Av6QB7HA&list=PLK7x5non_QDrnObIXO2l7r-mhoxmQeRXx&index=5)<br/>
> &nbsp; &nbsp; &nbsp; **MSO-Scripts: Tracing RAM Usage** (_Video Link_)
