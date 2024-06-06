## UNDER CONSTRUCTION ##

### <u>The Short Story</u> ###

This is a definitive guide to understanding, measuring, and tracing Windows Memory Management.


Out-of-Memory:
* The process's virtual address space is exhausted.
* The [system's virtual address space (the "System Commit Charge")](https://learn.microsoft.com/en-us/archive/technet-wiki/2248.perfguide-out-of-system-committed-memory) is exhausted.

Note that RAM usage is _seldom_ related to out-of-memory issues.
But excessive RAM usage is commonly related to system and application slowdowns:
* It takes time and resources to 'populate' large amounts of RAM.
* Paging...
* Caching...

### <u>The Long Story</u> ###

#### <u>Virtual Address Space</u> ####
Within a Windows process, every byte of accessible memory has an address (a number).

The range of available addresses is the _Address Space_ of the process.

Every process has its own private, Virtual Address Space.

> **Address Space per Process** on 64-bit Windows:<br>
> * **32-bit Processes:**<br/>
> 2<sup>32</sup> = 4 GB = 4.3 billion bytes &nbsp; (OR
> 2<sup>31</sup> = 2 GB = 2.1 billion bytes _when not linked with_: [/LARGEADDRESSAWARE](https://learn.microsoft.com/en-us/cpp/build/reference/largeaddressaware-handle-large-addresses))
> * **64-bit Processes:**<br/>
> 2<sup>47</sup> = 128 TB = 140 trillion bytes

> [!NOTE]
> **Out-of-Memory** happens when the Virtual Address Space of a process is exhausted such that there is no contiguous range of addresses available to accommodate a new allocation request.
> (This failure mode is typically limited to 32-bit processes.)

See also: [Windows Memory and Address Space Limits](https://learn.microsoft.com/en-us/windows/win32/memory/memory-limits-for-windows-releases#memory-and-address-space-limits)

#### <u>Virtualized RAM</u> ####
There's never enough RAM:
* There may be may hundreds of processes running, each with its own virtual address space of 4 GB or 128 TB.
* Every process's address space can be fully allocated and populated with RAM.
* _There's not nearly that much physical RAM installed on the system!_

Windows virtualizes physical RAM to appear infinitely available by way of _demand paging_:
* RAM is divided into 4 KB _pages_.
* When "memory" is allocated for any purpose, it occupies virtual address space _but uses NO RAM._
* PAGED IN: When that "memory" is first accessed (read or write), the system places pages of virtualized RAM there, populated with their data/code.
* PAGED OUT: When physical RAM is needed elsewhere, the system ensures that its current data is stored on disk before repurposing it.
* Modified data may eventually get _paged out_ to the [system pagefile](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/introduction-to-the-page-file#system-committed-memory), usually: c:\pagefile.sys<br/>
(Exception: modified data which is part of a writable [Memory Mapped File](https://learn.microsoft.com/en-us/windows/win32/memory/file-mapping) will _page out_ to that file.)

See also: [Virtual Address Space and Physical Storage](https://learn.microsoft.com/en-us/windows/win32/memory/virtual-address-space-and-physical-storage)

#### <u>Committed Address Space</u> ####
A process's virtual address space is divided into regions, each in one of three states:
* **Free:** Currently unallocated and inaccessible.
* **Reserved:** Currently unused and inaccessible until specifically allocated.
* **Committed:** Allocated and accessible. (RAM will be associated with this region only on demand, as accessed.)

See also: [Page State](https://learn.microsoft.com/en-us/windows/win32/memory/page-state)

#### <u>Commit-Charge</u> ####
All _committed_ regions of virtual address space must have a corresponding "backing file" on disk to effect the virtualization.

...

The Commit-Charge is a subset of the committed address space.

> [!NOTE]
> The Commit-Charge is sometimes referred to (ambiguously) as _Committed_ or _The Commit_.

See also: [Commit-Charge](https://en.wikipedia.org/wiki/Commit_charge)