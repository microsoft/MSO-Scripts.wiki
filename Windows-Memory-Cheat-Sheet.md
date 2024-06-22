## UNDER CONSTRUCTION ##

"Memory" is an ambiguous term, with various meanings, classes and categories that are often misunderstood.<br/>

What follows is a definitive, step-by-step guide to understanding, measuring, and tracing Windows Memory Management.

<a name="MemoryManager" />

**The Windows Memory Manager provides for the following:**

1. Every process gets its own private Virtual Address Space:
   - For 32-bit Process:   4 GB = 2^32 = ~4.3 billion  bytes / addresses, [maximum](https://learn.microsoft.com/en-us/windows/win32/memory/memory-limits-for-windows-releases#memory-and-address-space-limits)
   - For 64-bit Process: 128 TB = 2^47 = ~140 trillion bytes / available addresses

2. Every process's _entire_ Virtual Address Space is _potentially_ populated with Virtualized RAM (containing code/data).

But the total Virtualized RAM in use across all processes may easily exceed the installed, Physical RAM on the device.<br/>
Therefore...

3. 'Memory' in Windows is _demand-paged:_<br/>
   - Loading a module, mapping a data file, or allocating a range of memory is simply a _bookkeeping event._
   - The corresponding code/data is paged-into the address space of the process _only as it is accessed_ (read or written) by the executing program.

In order for this system to work:

4. Every memory object in a process's address space is _backed by_ or _charged to_ a corresponding file on disk, where code/data is also stored.
   - Code and Data in a module image is (mostly) _backed by_ the module on disk.
   - A Memory Mapped File is _backed by_ its corresponding file on disk.
   - Other memory allocations are _backed by_ and _charged to_ the [system pagefile](https://learn.microsoft.com/en-us/windows/win32/memory/virtual-address-space-and-physical-storage#:~:text=paging%20file%20on%20disk).

<a name="definitions" />

### Key Definitions ###
   - **Address Space:** the totality of all numerical addresses accessible by a process. (Every byte of memory has an address.)
   - **Memory Page:** a unit of memory management. RAM and Address Space are managed as (usually) 4 KB pages.
   - **Paging (Swapping):** moving code/data into and out of a process's address space via [Virtualized RAM](https://learn.microsoft.com/en-us/windows/win32/memory/virtual-address-space-and-physical-storage).
   - **System Pagefile:** backing file(s) for virtualized data not otherwise backed by a module or data file. Usually: c:\pagefile.sys
   - **Hard Page-in:** page(s) of RAM must be populated with code/data _from disk_ before entering the process's address space.
   - **Soft Page-in:** page(s) of RAM are _already cached_ with code/data, or contain zeros, upon entering the process's address space.
   - **Working Set:** the system's accounting of how RAM is currently assigned to each process.
   - **Trimming:** removing Virtualized RAM from one or more processes so that it may be used elsewhere. (This reduces the Working Set.)
   - **Memory Pressure:** demand for Virtualized RAM which exceeds available Physical RAM, requiring trimming.
   - **Image:** the in-memory representation of a module on disk (.exe/.dll).
   - **Section:** the in-memory representation of a data file on disk. A [memory-mapped file, or file mapping](https://learn.microsoft.com/en-us/windows/win32/memory/file-mapping).
   - **Pagefile-backed Section:** a range of memory backed by the system pagefile, with a handle which may be shared across processes.
   - **Copy-on-Write:** data originally loaded from and backed by a file/module on disk, but forked to a private copy when modified.

<br/>

<a name="commit" />

### Committed Address Space and "Commit Charge" ###

Every page of a process's Address Space is in [one of three states](https://learn.microsoft.com/en-us/windows/win32/memory/page-state):
* **Committed:** allocated and accessible
* **Reserved:** inaccessible until explicitly allocated
* **Free:** unallocated and inaccessible

Virtually all of the **Committed Address Space** is _backed by_ file objects: modules, data files, [the system pagefile](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/introduction-to-the-page-file#:~:text=page%20files%20extend)

[**Commit Charge**](https://en.wikipedia.org/wiki/Commit_charge) is the subset of the **Committed Address Space** in each process _backed by_ (_charged to_) the system pagefile.

[**System Commit Charge Limit**](https://learn.microsoft.com/en-us/archive/technet-wiki/2248.perfguide-out-of-system-committed-memory#system-committed-memory:~:text=system%20commit%20limit) (or **System Virtual Memory Limit**) is the sum total size of all pagefiles on the system plus the size of Physical RAM. _The sum total **Commit Charge** across the entire system cannot exceed this limit._

> [!NOTE]
> In some configurations, Windows will limit the automatic growth of its pagefiles to 3X Physical RAM size, for a total **System Commit Charge Limit** of 4X installed RAM.<br/>
> The size of system pagefiles can also be [set manually](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/how-to-determine-the-appropriate-page-file-size-for-64-bit-versions-of-windows).

See also: [Commit Charge vs. Committed Address Space](Reference-Set#commit)

<br/>

<a name="OOM" />

### Out-of-Memory Conditions (OOM) ###
1. **Commit Charge:** OOM occurs when a requested allocation would cause the sum total Commit Charge across all processes to exceed [the System Commit Charge Limit](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/introduction-to-the-page-file#system-committed-memory:~:text=system%20commit%20memory%20limit).
2. **Virtual Address Space:** OOM occurs when there is no contiguous range within the Address Space of a process available to satisfy an allocation request. (Typically for a 32-bit process.)
3. **Physical RAM:** OOM faults _almost never_ occur due to insufficient RAM. Nevertheless, excessive paging due to system-wide demands on limited Physical RAM can cause substantial slowdowns.

TODO: Tools for these three measurements

> [!IMPORTANT]
> TRUE or FALSE?<br/>
> **Unused Memory is _Wasted Memory._**
> * **Application:** FALSE - RAM unused by an application is _not wasted_.
> * **Operating System:** TRUE - The OS should put _all installed RAM_ to good use.
>
> The Desktop OS makes use of otherwise unused RAM to improve system responsiveness through a cache called the **Standby List.**

<br/>

<a name="standby" />

### The Standby List: Code and Data Caching ###
Physical RAM usage can be categorized in various ways, particularly:
* **Active / In Use:** RAM used by processes, drivers or the operating system.
* **Modified:** RAM whose contents must be flushed to disk before being reused.
* **Standby:** RAM containing cached code/data not currently in use.
* **Zeroed:** RAM containing 0000 and ready for use.
* **Free:** RAM needing to be zeroed or loaded with data before use.

> [!NOTE]
> See the current Physical RAM usage using:
> * [RAMMap](https://sysinternals.com/downloads/rammap): &nbsp; 'Use Counts' tab
> * [Task Manager](https://learn.microsoft.com/en-us/shows/inside/task-manager): &nbsp; Performance > Memory > [Memory composition bar chart](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/introduction-to-the-page-file#system-committed-memory)

<br/>

<a name="qanda" />

CONSIDER:<br/>
A process loads and pages-in a module or data file, then unloads it.<br/>
**Q:** Where does that code/data go, once unloaded?<br/>
**A:** It goes to the **Standby List**: RAM containing cached code/data awaiting future use.

**Q:** What about a system service which speculatively preloads code/data into unused RAM (Standby List) to improve responsiveness?<br/>
**A:** This is the [SysMain (SuperFetch)](https://answers.microsoft.com/en-us/windows/forum/all/what-is-sysmain-and-why-does-it-sometimes-use-a/1ec873ab-ae92-4935-96a2-b32c691d247a) system service, active on Desktop versions of Windows.

**Q:** Can I see what code/data is currently in this 'Standby List'?<br/>
**A:** Yes: [RAMMap](https://sysinternals.com/downloads/rammap) > File Summary tab > Standby column

**Q:** Does the 'Standby List' _compete_ with my application for available RAM?<br/>
**A:** NO. Its RAM is released whenever needed elsewhere. Lowest priority data is released first.

> [!CAUTION]
> Extensive memory usage by a process or driver has _opportunity cost._<br/>
> Large amounts of RAM used by an application might otherwise have been used by the OS for improving system responsiveness via the Standby List.


TODO:

ETW: Resident Set, Reference Set (Allocated and File), Memory Stats, Commit Charge

Process Explorer

RAMMap

VMMap

Task Manager

Modern C++: What You Need to Know (Herb Sutter, Build 2014)<br/>
Memory Locality often drives Performance<br/>
https://www.youtube.com/watch?v=TJHgp1ugKGM&t=1410s