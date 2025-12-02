## The Short Story ##

For a computer, "Memory" is an ambiguous term, with various classes and categories that are often misunderstood.

What follows is a definitive, step-by-step guide to understanding, measuring, and tracing Windows Memory.

In brief:
- Windows provides to each running Process a private **Virtual Address Space** entirely filled with available **Virtualized RAM**.

- To facilitate virtualization, every object in **Virtual Memory** is _backed by_ (_charged to_) a corresponding file on disk: module, data file, or **pagefile**.

- **Out-of-Memory** occurs after **a)** a process's Virtual Address Space is fully allocated, or **b)** the system's **pagefile** is fully committed.

- **Memory Pressure** occurs when demands for **Virtualized RAM** exceed the available **Physical RAM**, causing delays due to **paging** (disk I/O to repurpose Physical RAM).

- Windows uses otherwise unoccupied **Physical RAM** as a file cache called the **Standby List** to improve system and application responsiveness.

- **Memory Latency** is an underappreciated source of execution slowness. Memory is fastest when its usage is **limited**, **local**, and **sequential**.

- Various **Software Tools** exist to measure and attribute memory usage. **Event Tracing for Windows (ETW)** can trace memory activity over time and identify the responsible code.

<br/>

<a name="contents" />

## Contents ##

* [The Windows Memory Manager](#MemoryManager)
* [Committed Address Space and Commit Charge](#commit)
* [Memory Compression](#compression)
* [Out-of-Memory Conditions (OOM)](#OOM)
* [The Standby List: Code and Data Caching](#standby)
* [Memory and Performance](#performance)
* [Memory Tools](#tools)
  * [Snapshot of Process Memory Usage](#vmmap) (VMMap, etc.)
  * [Snapshot of System RAM Usage](#rammap) (RAMMap, etc.)
  * [ETW Traces of Memory Usage](#etw)
* [More to Explore](#explore)
<br/>

__________________________

## The Long Story ##

<a name="MemoryManager" />

**The Windows Memory Manager provides for the following:**

1. Every process gets its own private Virtual Address Space:
   - For 32-bit Process: &nbsp; &nbsp; 4 GB = 2<sup>32</sup> = ~4.3 billion  bytes / addresses ([maximum, depending on build & OS settings](https://learn.microsoft.com/en-us/windows/win32/memory/memory-limits-for-windows-releases#memory-and-address-space-limits))
   - For 64-bit Process: 128 TB = 2<sup>47</sup> = ~140 trillion bytes / available addresses

2. Every process's _entire_ Virtual Address Space is _potentially_ populated with Virtualized RAM (containing code/data).

&nbsp; But the total Virtualized RAM in use across all processes may easily exceed the installed Physical RAM on the device.<br/>
&nbsp; Therefore...

3. 'Memory' in Windows is _demand-paged:_
   - Loading a module, mapping a data file, or allocating a range of memory is simply a _bookkeeping event._
   - The corresponding code/data is paged-into the address space of the process _only as it is accessed_ (read or written) by the executing program.

&nbsp; In order for this system to work:

4. Every memory object in a process's address space is _backed by_ or _charged to_ a corresponding file on disk, where code/data is also stored.
   - Code and Data in a module image is (mostly) _backed by_ the module on disk (.exe/.dll).
   - A [Memory Mapped File](https://learn.microsoft.com/en-us/windows/win32/memory/file-mapping) is _backed by_ its corresponding file on disk.
   - Other memory allocations are _backed by_ and _charged to_ the [system pagefile](https://learn.microsoft.com/en-us/windows/win32/memory/virtual-address-space-and-physical-storage#:~:text=paging%20file%20on%20disk).

<a name="definitions" />

### Key Definitions ###
   - **Address Space:** the totality of all numerical addresses accessible by a process. (Every byte of memory has an address.)
   - **Memory Page:** a unit of memory management. RAM and Address Space are managed as (usually) 4 KB pages.
   - **Paging (Swapping):** moving code/data into and out of a process's address space via [Virtualized RAM](https://learn.microsoft.com/en-us/windows/win32/memory/virtual-address-space-and-physical-storage).
   - **System Pagefile:** backing file(s) for virtualized data not otherwise backed by a module or data file. Usually: c:\pagefile.sys
   - **Hard Page Fault:** page(s) of RAM must be [populated with code/data _from disk_](https://techcommunity.microsoft.com/t5/ask-the-performance-team/the-basics-of-page-faults/ba-p/373120#:~:text=hard%20page%20faults%20and%20soft%20page%20faults) before entering the process's address space.
   - **Soft Page Fault:** page(s) of RAM are _already cached_ with code/data, or contain zeros, before entering the process's address space.
   - **Working Set:** the system's accounting of [how Physical RAM is currently assigned](https://learn.microsoft.com/en-us/windows/win32/memory/working-set) to each process.
   - **Trimming:** removing Physical RAM from one or more processes so that it may be used elsewhere. (This reduces the Working Set.)
   - **Memory Pressure:** demand for Virtualized RAM exceeds available Physical RAM, [requiring trimming](https://learn.microsoft.com/en-us/windows/win32/memory/working-set#:~:text=trims%20pages%20from%20the%20working%20set).
   - **Image:** the in-memory representation of an executable module on disk (.exe/.dll).
   - **Section:** the in-memory representation of a data file on disk. A [memory-mapped file, or file mapping](https://learn.microsoft.com/en-us/windows/win32/memory/file-mapping).
   - **Pagefile-backed Section:** a range of memory backed by the system pagefile, with a handle which may be shared across processes.
   - **Copy-on-Write:** data originally loaded from and backed by a file or module on disk, but forked to a private copy when modified.

<br/>

__________________________

<a name="commit" />

### Committed Address Space and "Commit Charge" ###

Every page of a process's Address Space is in [one of three states](https://learn.microsoft.com/en-us/windows/win32/memory/page-state):
* **Committed:** allocated and accessible
* **Reserved:** inaccessible until _explicitly_ committed by address range
* **Free:** inaccessible, but available to be committed

Virtually all of the **Committed Address Space** is _backed by_ file objects: modules, data files, or [the system pagefile](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/introduction-to-the-page-file#:~:text=page%20files%20extend)

[**Commit Charge**](https://en.wikipedia.org/wiki/Commit_charge) is the subset of the **Committed Address Space** in each process _backed by_ (_charged to_) the system pagefile.

[**System Commit Charge Limit**](https://learn.microsoft.com/en-us/archive/technet-wiki/2248.perfguide-out-of-system-committed-memory#system-committed-memory:~:text=system%20commit%20limit) (or **System Virtual Memory Limit**) is the sum total size of all pagefiles on the system plus the size of Available Physical RAM.

_The sum total **Commit Charge** across the entire system cannot exceed the **System Commit Charge Limit**._

<br/>

> [!NOTE]
> In some configurations, Windows will limit the automatic growth of its pagefiles to [3X Physical RAM size](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/how-to-determine-the-appropriate-page-file-size-for-64-bit-versions-of-windows#system-managed-page-files), for a total **System Commit Charge Limit** of 4X installed RAM. The size of system pagefiles can also be [set manually](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/how-to-determine-the-appropriate-page-file-size-for-64-bit-versions-of-windows).

See also: [Commit Charge vs. Committed Address Space](Reference-Set#commit)

<br/>

__________________________

<a name="compression" />

## Memory Compression ##

The Windows 10/11+ Memory Manager provides a _compressed memory pagefile_:<br/>
Instead of paging out less-used data to the system pagefile on disk (eg. `c:\pagefile.sys`), it can instead be compressed (usually ~55-60%) to a RAM-store.  (The compressed store can later be paged out to the physical pagefile on disk, if needed.)

<u>How to measure Compressed Memory</u>
* Task Manager > Performance tab > Memory > In use (Compressed)
- [Process Explorer](https://sysinternals.com/Downloads/Process-Explorer) > System process > Memory Compression
* PowerShell: `Get-Process -Name 'Memory Compression'`

<u>Deeper Dive</u>
* [**Memory Compression in Windows**](https://learn.microsoft.com/en-us/shows/Seth-Juarez/Memory-Compression-in-Windows-10-RTM) _Video_<br/>
  _A detailed discussion of how the Windows Memory Manager works, with one of the principal developers._
- [Windows 10: Memory Compression](https://riverar.github.io/insiderhubcontent/memory_compression.html)<br/>
  _Note that the memory used by the compressed pagefile mechanism is now categorized separately as "Memory Compression."_
* [Reclaiming Memory from Windows Metro-style Apps](https://www.youtube.com/watch?v=Gcf6TVTU12s) _Video_
- PowerShell: [MMAgent (Memory Manager Agent)](https://learn.microsoft.com/en-us/powershell/module/mmagent/) (_Advanced_)

<br/>
__________________________

<a name="OOM" />

### Out-of-Memory Conditions (OOM) ###

1. **Commit Charge:** OOM occurs when a requested Virtual Memory allocation would cause the sum total Commit Charge across all processes to exceed [the System Commit Charge Limit](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/introduction-to-the-page-file#system-committed-memory:~:text=system%20commit%20memory%20limit).

2. **Virtual Address Space:** OOM occurs when there is no contiguous range within the Virtual Address Space of a process available to satisfy an allocation request. (Typically for a 32-bit process: 4 GB max)

3. **Physical RAM:** OOM failures _almost never_ occur due to insufficient RAM. Nevertheless, excessive paging due to system-wide demands on limited Physical RAM can cause [substantial slowdowns](#performance).

> [!IMPORTANT]
> TRUE or FALSE?<br/>
> **Unused Memory is _Wasted Memory._**
> * **Application:** FALSE - RAM left unused by an application is _not wasted_.
> * **Operating System:** TRUE - The OS should put _most all Physical RAM_ to good use.
>
> The Desktop OS makes use of otherwise unused RAM to improve system responsiveness through a cache called the [Standby List](#standby).

<br/>

__________________________

<a name="standby" />

### The Standby List: Code and Data Caching ###
Physical RAM usage can be categorized in this way:
* **Active / In Use:** RAM used by processes, drivers or the operating system.
* **Standby:** RAM containing cached code/data not currently in use. &#x25C4; &#x25C4; &#x25C4;
* **Modified:** RAM whose contents must be flushed to disk before being reused.
* **Zeroed:** RAM containing all zeros and ready for use.
* **Free:** RAM needing to be zeroed or loaded with data before use.

<br/>

<a name="qanda" />

**CONSIDER:**<br/>
A process loads and pages-in a module or data file, then unloads it.

**Q:** &nbsp;What happens to that RAM containing code/data, once its module is unloaded?<br/>
**A:** &nbsp;It goes to the **Standby List:** RAM containing cached code/data awaiting future use.

**Q:** &nbsp;What about a system service which _speculatively preloads_ code/data from disk into unused RAM (Standby List) to improve responsiveness?<br/>
**A:** &nbsp;This is the [SysMain (SuperFetch)](https://answers.microsoft.com/en-us/windows/forum/all/what-is-sysmain-and-why-does-it-sometimes-use-a/1ec873ab-ae92-4935-96a2-b32c691d247a) system service, active on Desktop versions of Windows.

**Q:** &nbsp;Can I see what code/data is currently in this 'Standby List'?<br/>
**A:** &nbsp;Yes: [RAMMap](https://sysinternals.com/downloads/rammap) > File Summary tab > Standby column

**Q:** &nbsp;Does the 'Standby List' _compete_ with my application for available RAM?<br/>
**A:** &nbsp;**No!** Its RAM is released whenever needed elsewhere. Lowest priority data is released first.

> [!CAUTION]
> Extensive memory usage by a process or driver has _opportunity cost._<br/>
> **Stage 1:** Large amounts of RAM used by an application might otherwise have been used by the OS for improving system responsiveness via the Standby List.<br/>
> **Stage 2:** Using large amounts of RAM in one process can cause [trimming and paging](https://learn.microsoft.com/en-us/windows/win32/memory/working-set#:~:text=trims%20pages%20from%20the%20working%20set) in others, inducing delays.<br/>
> **Stage 3:** When processes or drivers compete for a substantial fraction of available Physical RAM, [thrashing](https://en.wikipedia.org/wiki/Memory_paging#Thrashing) may occur, slowing the system substantially.

> [!NOTE]
> See the current Physical RAM usage using any of these Microsoft tools:
> * [RAMMap](https://sysinternals.com/downloads/rammap): &nbsp; 'Use Counts' tab. &nbsp; To see the Standby List: &nbsp; 'File Summary' tab > 'Standby' column.
> * [Task Manager](https://learn.microsoft.com/en-us/shows/inside/task-manager): &nbsp; Performance > Memory > [Memory composition bar chart](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/introduction-to-the-page-file#system-committed-memory)
> * [Resource Monitor](https://techcommunity.microsoft.com/t5/ask-the-performance-team/using-resource-monitor-to-troubleshoot-windows-performance/ba-p/375008#:~:text=physical%20memory): &nbsp; Memory tab > Physical Memory bar chart
> * [ETW - Resident Set](Reference-Set#resident): &nbsp;a snapshot of physical RAM usage

<br/>

__________________________

<a name="performance" />

## Memory and Performance ##

> "Out of CPU, memory and disk, memory [RAM] is typically the most important for overall system performance. The more, the better."<br/>
-[Mark Russinovich](https://www.cnblogs.com/Chary/p/16941618.html#:~:text=memory%20is%20typically%20the%20most%20important)

Memory virtualization and caching are transparent to the application as it executes. But that transparency cannot hide substantial **latency and slowdowns** when memory is accessed haphazardly or inefficiently.

#### Memory is fastest when its usage is <u>Limited</u>, <u>Local</u>, and <u>Sequential</u>. ####

1. **Limited:**
   * **Data-filled RAM requires time and energy to write and read.** Therefore, in general, _the greater the Working Set (RAM usage) of a process, the slower it launches and runs._  ([Time/Space Tradeoff](https://en.wikipedia.org/wiki/Space%E2%80%93time_tradeoff) describes a narrow set of algorithms where using _more_ memory can sometimes result in _faster_ execution. _[So measure it](#tools)!_)
   * **Memory usage has _opportunity costs._** Large amounts of RAM used by an application could have been used by Windows' [Standby List](#standby) (file cache) to improve system responsiveness.
   * **[Memory Pressure](https://techcommunity.microsoft.com/t5/ask-the-performance-team/an-overview-of-troubleshooting-memory-issues/ba-p/372673#:~:text=memory%20pressure) induces [paging delays](https://techcommunity.microsoft.com/t5/ask-the-performance-team/an-overview-of-troubleshooting-memory-issues-part-two/ba-p/372679#:~:text=Page%20Faults%2e)** when the Memory Manager must _trim_ Physical RAM from other processes to satisfy new demands.

2. **Local:**
   * **Data Locality** organizes data elements to be cached and accessed together, speeding execution by reducing latency.
   * **Code Locality** requires tools (such as PGO) to optimize code layout so as to load fewer memory pages along common execution paths.<br/>
   _See: Profile Guided Optimization (PGO) - [Basic Block Optimization](https://learn.microsoft.com/en-us/cpp/build/profile-guided-optimizations#:~:text=Basic%20Block%20Optimization) or [Basic Block Reordering](https://devblogs.microsoft.com/cppblog/pogo/#:~:text=Basic%20Block%20Reordering)_

3. **Sequential:**<br/>
   Sequential data access is _far faster_ than random access. This is true for accessing data on disk ([SDD or HDD](https://support.microsoft.com/en-us/windows/all-about-ssd-hdd-and-storage-types-9c6c7c59-7d1c-4611-9ba9-676d53cc0ff1)), in RAM, and via CPU caches. (cf. [Burst Mode](https://en.wikipedia.org/wiki/Burst_mode_(computing)))<br/>
   * **Disk:** To test your own disk's Sequential vs. Random Access speed, run (_as Administrator_):<br/>
   `winsat disk -read -seq` _and_ `winsat disk -read -ran`
   * **RAM:** Physical RAM delivers data usually in 64-byte blocks (cache lines), and [adjacent blocks in rapid succession via Burst Mode](https://www.youtube.com/watch?v=9BjVUmaXaCQ&t=413s).
   * **CPU:** Modern CPUs predict regular, sequential data access patterns [to prefetch the caches](https://en.wikipedia.org/wiki/Cache_prefetching#:~:text=Data%20prefetching%20fetches%20data%20before%20it%20is%20needed).

   _Therefore, traversing data structures which rely on 'pointer chasing' to access separately allocated nodes (eg. linked lists, trees, ...) may be **far slower** than traversing adjacent array elements. (!)_

* **Practical Guidance** (Videos):

   * **[Memory Locality often drives Performance!](https://www.youtube.com/watch?v=TJHgp1ugKGM&t=1410s)**, _Modern C++: What You Need to Know_, Herb Sutter, Build 2014<br/>
   _"Assume your CPU has a prefetcher. If you're not using it, your code is not as efficient as it could be!"_ (0:40:39)

   * **[CPU Caches and Why You Care](https://www.youtube.com/watch?v=WDIkqP4JbkE&t=47s)**, Scott Meyers, code::dive conference 2014<br/>
   _"CPU caches ultimately determine the performance of your program. It does not matter what programming language you are using. ..."_ (0:00:51)

   * **[Native Code Performance and Memory](https://www.youtube.com/watch?v=kUpKE2F2lHc)**, Eric Brumer, Build 2013<br/>
   _"Memory really matters: Working Set, Caching, Spatial and Temporal Locality of Access."_ (0:01:29)

<br/>

__________________________

<a name="tools" />

## MEMORY TOOLS ##

<a name="vmmap" />

### VMMap: Per-process Memory Usage ###

[VMMap](https://sysinternals.com/downloads/vmmap) is a Microsoft [SysInternals](https://learn.microsoft.com/en-us/sysinternals/) tool which reveals the Windows memory bookkeeping for _one specific process._

There are many numbers and colors (categories), but each is an essential aspect of per-process memory usage.

![VMMap Screenshot](https://github.com/microsoft/MSO-Scripts/assets/48113725/ccd8e457-dc47-43ed-904f-39a322271894)<br/>
Screenshot of Sysinternals VMMap

**<u>Bar Charts (top)</u>**<br/>
**Committed:** [Committed Virtual Address Space](https://learn.microsoft.com/en-us/windows/win32/memory/page-state#:~:text=committed%20page%20) of the process<br/>
**Private Bytes:** Private Commit Charge\* of the process<br/>
**Working Set:** Physical RAM assigned to the process<br/>
_Color Legend: see the Type column of the middle table._

**<u>Memory Categories (middle table rows)</u>**<br/>
**Image:** in-memory representation of an executable module (.exe/.dll)<br/>
**Mapped File:** data file mapped into memory - [mapfile](https://learn.microsoft.com/en-us/windows/win32/memory/file-mapping)<br/>
**Shareable\*:** [pagefile-backed section](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/file-backed-and-page-file-backed-sections#:~:text=page%2dfile%2dbacked%20section), shareable across processes<br/>
&nbsp;  _In a 64-bit process, 2+ TB in the Size column is likely _reserved_ address space due to [Control Flow Guard](https://learn.microsoft.com/en-us/windows/win32/secbp/control-flow-guard)._<br/>
**Private Data\*:** memory allocated via VirtualAlloc (except the Windows Heap)<br/>
**Heap:** memory acquired by the Windows Heap Manager<br/>
**Managed Heap:** memory acquired by the [CLR Managed GC Allocator](https://learn.microsoft.com/en-us/dotnet/standard/automatic-memory-management)<br/>
**Stack:** memory allocated/reserved for each [thread's stack](https://learn.microsoft.com/en-us/windows/win32/procthread/thread-stack-size) (usually 1 MB address space) &nbsp; _Also: [stack guard page](https://devblogs.microsoft.com/oldnewthing/20220203-00/?p=106215)_<br/>
**Page Table:** Windows memory bookkeeping<br/>
**Unusable:** Virtual Address Space unusable due to allocation alignment and granularity<br/>
**Free†:** Virtual Address Space available for allocation

**<u>Memory Characteristic (middle table columns)</u>**<br/>
**Size:** total Virtual Address Space of the memory region<br/>
**Committed:** Virtual Address Space in the [Committed state](https://learn.microsoft.com/en-us/windows/win32/memory/page-state#:~:text=committed%20page%20)<br/>
**Private\*:** the Private [Commit Charge](#commit) of the memory region (subset of Committed)<br/>
**Total WS:** the Physical RAM assigned to the region<br/>
**Private WS:** the Physical RAM which cannot be shared across processes (such as Heap)<br/>
**Shareable WS:** the Physical RAM which can be shared across processes (such as executable code)<br/>
**Shared WS:** the Physical RAM which is currently shared across processes (subset of Shareable WS)<br/>
**Locked WS:** the Physical RAM which cannot be paged-out<br/>
**Blocks:** sub-regions of differing sub-characteristics such as Protection<br/>
**Largest†:** the largest block of contiguous Virtual Address Space with this characteristic

**† The Largest/Free value** is the largest block of contiguous Virtual Address Space available for a single new allocation, loaded module, mapped file, etc. (This is typically a concern only for 32-bit processes, where the total available address space is 4 GB, max.) For example, if the largest free block is less than 1 MB then thread creation (with a 1 MB stack reservation) will fail.

**\* The Commit Charge** is sometimes subdivided into **Private** and **Shareable** so that when summing across processes (to compare against the [System Commit Charge Limit](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/introduction-to-the-page-file#system-committed-memory:~:text=system%20commit%20memory%20limit)), the Shareable section can avoid double-counting. In VMMap, the Process Commit Charge is roughly the sum of Private Total + Committed Shareable values (middle table).<br/>
&nbsp; &nbsp; &#x2022; **Private:** usually allocated via VirtualAlloc (often through the Windows Heap)<br/>
&nbsp; &nbsp; &#x2022; **Shareable:** usually a [Pagefile-backed Section](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/file-backed-and-page-file-backed-sections#:~:text=page%2dfile%2dbacked%20section) - a file mapping against the system pagefile, with a shareable handle

**<u>See Also:</u>**
* [VMMap - A Peek Inside Virtual Memory](https://techcommunity.microsoft.com/t5/ask-the-performance-team/vmmap-a-peek-inside-virtual-memory/ba-p/374502)
* [VMMap](https://learn.microsoft.com/en-us/shows/defrag-tools/7-vmmap) (Video)
* [Process Explorer](https://learn.microsoft.com/en-us/shows/defrag-tools/2-process-explorer#time=39m57s) > Process > Properties > Performance

<br/>

__________________________

<a name="rammap" />

### RAMMap: System-wide Memory Usage ###

[RAMMap](https://sysinternals.com/downloads/rammap) is another Microsoft [SysInternals](https://learn.microsoft.com/en-us/sysinternals/) tool which gives a snapshot of how Physical RAM is being employed across the system.

![RAMMap Screenshot](https://github.com/microsoft/MSO-Scripts/assets/48113725/dbea43bc-15ea-4010-a418-221624d312a0)<br/>
Screenshot of SysInternals RAMMap

**<u>Use Counts tab - Columns</u>**<br/>
**Active:** RAM in the [Working Set](https://learn.microsoft.com/en-us/windows/win32/memory/working-set) of process(es) or the system<br/>
**Standby:** RAM containing cached [code/data cached from disk](#standby), not part of any Working Set<br/>
**Modified:** RAM with modified data waiting to be flushed to its backing store on disk before reuse<br/>
**Zeroed:** RAM cleared of data and available for use<br/>
**Free:** RAM needing to be cleared or loaded with data before reuse (for security)<br/>
**Bad:** RAM pages identified as defective and excluded from use

**<u>Use Counts tab - Rows</u>**<br/>
**Process Private:** RAM which cannot be shared a across processes (heap, stack, etc.)<br/>
**Shareable:** [Pagefile-backed Section](https://learn.microsoft.com/en-us/previous-versions/ms810613(v=msdn.10)#shared-memory-in-windows-nt), shareable across processes<br/>
**Mapped File:** [Module Images](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/modules) and [Memory-mapped datafiles](https://learn.microsoft.com/en-us/previous-versions/ms810613(v=msdn.10)#shared-memory-in-windows-nt:~:text=share%20data%20that%20is%20backed%20by%20the%20pagefile)<br/>
**Paged Pool:** Kernel Memory Manager - pageable to disk<br/>
**Nonpaged Pool:** Kernel Memory Manager - not pageable to disk<br/>
**Page Table:** Windows Memory Manager bookkeeping<br/>
**System PTE:** Page Table Entries for managing virtual memory<br/>
**Session Private:** [Memory that is private to a particular logged in session](https://techcommunity.microsoft.com/t5/ask-the-performance-team/sessions-desktops-and-windows-stations/ba-p/372473)<br/>
**Metafile:** [NTFS filesystem metadata](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2003/cc781134(v=ws.10)#master-file-table) (_unrelated to .wmf/.emf files_)<br/>
**Driver Locked:** nonpageable RAM allocated by a kernel driver<br/>
**Kernel Stack:** RAM used by kernel thread stacks<br/>
**AWE:** [Address Windowing Extensions](https://learn.microsoft.com/en-us/windows/win32/memory/address-windowing-extensions)<br/>
**Large Page:** [nonpageable RAM allocated and managed in much larger units](https://learn.microsoft.com/en-us/windows/win32/memory/large-page-support)<br/>
**Unused:** Mostly zeroed and free RAM

**<u>Processes tab:</u>** RAM usage associated with individual processes. (Only _Private_ memory is part of the [Working Set](https://learn.microsoft.com/en-us/windows/win32/memory/working-set).)

**<u>File Summary tab:</u>** RAM containing file/module code/data. (Only _Active_ memory is part of a Working Set.)

**<u>See Also:</u>**
* [Introduction to the SysInternals Tool: **RAMMap**](https://techcommunity.microsoft.com/t5/ask-the-performance-team/introduction-to-the-new-sysinternals-tool-rammap/ba-p/374717)
* [**RAMMap**: Defrag Tools #6](https://learn.microsoft.com/en-us/shows/defrag-tools/6-rammap) (Video)
* [**Process Explorer**](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer) > View > System Information
* [**Process Explorer** / Memory: Defrag Tools #2](https://learn.microsoft.com/en-us/shows/defrag-tools/2-process-explorer#time=09m00s) (Video)
* [**Resource Monitor**](https://techcommunity.microsoft.com/t5/ask-the-performance-team/using-resource-monitor-to-troubleshoot-windows-performance/ba-p/375008#:~:text=physical%20memory): Memory tab
* [**Task Manager**](https://learn.microsoft.com/en-us/shows/inside/task-manager#time=01m37s) > Performance > Memory (Video)

<br/>

__________________________

<a name="etw" />

### ETW: Event Tracing for Windows ###

ETW provides various ways to capture memory snapshots and traces.

**<u>Memory Stats</u>:** per process every ½ second

Every ½ second [capture statistics](Reference-Set#stats) on the various categories of memory usage for all running processes: Working Set, Commit Charge, Process Virtual Size

**<u>Resident Set</u>:** snapshot of physical RAM usage

The [Resident Set](Reference-Set#resident) is a detailed, single snapshot of how physical RAM is currently employed on the system and distributed across the running processes, including the modules and data files.

**<u>Commit Charge</u>:** trace of charges to the System Pagefile

The [Commit Charge](Reference-Set#ccharge) is the subset of the Committed Virtual Address Space which is charged to (backed by) the system pagefile. The sum total Commit Charge across the system cannot exceed the [System Commit Charge Limit](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/introduction-to-the-page-file#system-committed-memory).

**<u>Reference Set</u>:** trace of RAM acquisition

[Reference Set](Reference-Set#reference-set) is a trace and accounting of RAM acquisition on demand by each process over a time interval.

See also: [Memory: Expose RAM Usage in Windows](https://www.youtube.com/watch?v=Cu9Av6QB7HA) _Video_

<br/>

__________________________

<a name="explore" />

## More to Explore ##

* Pushing the Limits of Windows:
> * [Physical Memory](https://www.cnblogs.com/Chary/p/16941618.html) <!-- Missing: https://learn.microsoft.com/en-us/archive/blogs/markrussinovich/pushing-the-limits-of-windows-physical-memory -->
> * [Virtual Memory](https://learn.microsoft.com/en-us/archive/blogs/markrussinovich/pushing-the-limits-of-windows-virtual-memory)
> * [Paged and Nonpaged Pool](https://learn.microsoft.com/en-us/archive/blogs/markrussinovich/pushing-the-limits-of-windows-paged-and-nonpaged-pool) (_The Kernel Mode Memory Manager_)
> * [Processes and Threads](https://learn.microsoft.com/en-us/archive/blogs/markrussinovich/pushing-the-limits-of-windows-processes-and-threads)
* [Memory Footprint Optimization](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/memory-footprint-optimization)
* [Windows Process Memory Usage Demystified](https://web.archive.org/web/20200117163439/http://blogs.microsoft.co.il/sasha/2016/01/05/windows-process-memory-usage-demystified/)
* [Where Did My Memory Go!?](https://techcommunity.microsoft.com/t5/ask-the-performance-team/mystery-memory-leak-where-did-my-memory-go/ba-p/1675369)
* [Physical and Virtual Memory in Windows 10](https://answers.microsoft.com/en-us/windows/forum/all/physical-and-virtual-memory-in-windows-10/e36fb5bc-9ac8-49af-951c-e7d39b979938)
* [Explore Support and Diagnostic Tools](https://learn.microsoft.com/en-us/training/modules/explore-support-diagnostic-tools/)
* [Expose Heap Memory Activity on Windows](https://www.youtube.com/watch?v=V_rMG_HTZyM&list=PLK7x5non_QDrnObIXO2l7r-mhoxmQeRXx) (Video)
* [Expose RAM Usage in Windows](https://www.youtube.com/watch?v=Cu9Av6QB7HA&list=PLK7x5non_QDrnObIXO2l7r-mhoxmQeRXx) (Video)
* [Mysteries of Memory Management Revealed (Part 1: Virtual Memory)](https://www.youtube.com/watch?v=AjTl53I_qzY) (Tech-Ed 2011 Video)
* [Mysteries of Memory Management Revealed (Part 2: Physical Memory)](https://www.youtube.com/watch?v=6KZdNsq1YV4) (Tech-Ed 2011 Video)
* [SysInternals Video Library](https://www.youtube.com/playlist?list=PL96F5PDvO1HHuVewlKWQDzzTUrhMm-wGS) (Video Playlist)
* [SysInternals at 25](https://www.youtube.com/playlist?list=PL96F5PDvO1HHRbaGiDmcI0v92nb4yIcm3) (Video Playlist)
* [Pool - Memory Analysis: Defrag Tools #48](https://learn.microsoft.com/en-us/shows/defrag-tools/48-wpt-memory-analysis-pool) (Video)
* [VirtualAlloc - Memory Analysis: Defrag Tools #49](https://learn.microsoft.com/en-us/shows/defrag-tools/49-wpt-memory-analysis-virtualalloc) (Video)
* [Memory Footprint and Leaks: Defrag Tools #154](https://learn.microsoft.com/en-us/shows/defrag-tools/154-memory-footprint-leaks) (Video)
