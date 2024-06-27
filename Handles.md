Tools such as [Task Manager](https://learn.microsoft.com/en-us/shows/inside/task-manager) and [Process Explorer](https://sysinternals.com/downloads/process-explorer) can show the number of system handles/objects in use by each process.<br/>
But what types of object handles are they? What code created them? Might some of them be leaked!?

### <u>Short Story</u> ###
There are [three classes of objects](https://docs.microsoft.com/en-us/windows/desktop/SysInfo/object-categories) within core Windows:
* **Kernel Objects:** Process, Thread, Module, Key (Registry), File, File Mapping, Event, Timer, ...
* **GDI Objects:** Font, Region, Palette, Pen, Brush, Bitmap, Device Context, ...
* **User Objects:** Window, Menu, Icon, Cursor, ...

A _handle_ is a reference to one of these objects.

### <u>Quick Start</u> ###
  * Download and unzip [MSO-Scripts](../archive/refs/heads/main.zip).<br/>
  * _MSO-Scripts_\\`TraceHandles Start`<br/>
  _Exercise the code._
  * _MSO-Scripts_\\`TraceHandles Stop`
  * _MSO-Scripts_\\`TraceHandles View`

  List all options:
  * _MSO-Scripts_\\`TraceHandles -?`

### <u>Screenshots</u> ###
#### Kernel Object Handles ####

![Table of Kernel Handles](https://github.com/microsoft/MSO-Scripts/assets/48113725/e35205f1-a9d5-4fab-9c26-fe1fa8263c87)<br/>
The Kernel Handles Chart/Table answers the question: What kernel objects were opened, and which may be leaked?

> **<u>Legend</u>**<br/>
> **Lifetime:** AIFI = "Allocated In, Freed Inside the trace",<br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;AIFO = "Allocated In, Freed Outside the trace" (any leaks would be included here), etc.<br/>
> **Handle Type:** Process, Thread, File, (Registry) Key, Event, (Memory Mapped) Section, Timer, Semaphore, etc.<br/>
> **Object Name:** File Path (type = File), Registry Path (type = Key), Object Name, etc.<br/>
> **Create Stack:** The execution stack which created the Kernel Handle/Object.<br/>
> **Count <sub>Sum</sub> :** The sum total number of Kernel Handle creations.<br/>
> **Count <sub>Peak Outstanding</sub> :** The greatest number of Kernel Handles open at any one time (with the time stamp).

<br/>

#### GDI and User Object Handles ####

![Table of GDI and User Handles](https://github.com/microsoft/MSO-Scripts/assets/48113725/fb3f9452-f479-4092-a7b2-08955f306729)<br/>
The GDI & User Handles Chart/Table answers the question: Why are there so many GDI and User objects/handles created? And which may be leaked!?

> **<u>Legend</u>**<br/>
> **Lifetime:** AIFI = "Allocated In, Freed Inside the trace",<br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;AIFO = "Allocated In, Freed Outside the trace" (any leaks would be included here), etc.<br/>
> **Handle Class:** GDI or USER<br/>
> **Handle Type:** GDI: Font, Region, Palette, Pen, Brush, Bitmap, Device Context, ...; USER: Window, Menu, Icon, Cursor, ...<br/>
> **Handle:** Numerical value of the handle when created.<br/>
> **Count:** Sum total number of handles created.<br/>
> **Duration:** Time from creation to deletion.<br/>
> **Create Stack:** Execution stack which created the handle.

>[!NOTE]
> In order to capture a trace of GDI & User Handles, Windows 10.0.18315 or later is required.<br/>
> In order for WPA to present GDI & User Handles as shown above, WPA from 2020 or later is required. Otherwise a different, event-based view of GDI & User Handles will be shown.

<br/>

#### Counting Handles Using Windows Task Manager ####

1. Launch Task Manager: Press Ctrl-Shift-Esc
2. If needed: click More Details (bottom left).
3. Select the Details tab.
4. Right-click a column header and choose Select Columns.
5. Enable: Handles, User objects, GDI objects / **OK**

![TaskMan-Rt-Click](https://github.com/microsoft/MSO-Scripts/assets/48113725/652c0f54-de9e-4ae9-a612-e5d1e42747ba)<br/>
Task Manager: Right-Click a Column Header, Enable 3 Handles Columns

#### Task Manager Columns: [Three Handle Categories](https://docs.microsoft.com/en-us/windows/win32/sysinfo/object-categories) ####
![TaskMan-HandlesX3](https://github.com/microsoft/MSO-Scripts/assets/48113725/8067f80a-425d-4ff6-8ff8-80ea57d48be6)<br/>
Task Manager: columns showing three types of Windows handles/objects

> **<u>Legend</u>**<br/>
> **Handles:** Kernel Object Handles - Process, Thread, Module, File, File Mapping, Event, Timer, ...<br/>
> **User Objects:** User Object Handles - Window, Menu, Icon, Cursor, ...<br/>
> **GDI Objects:** GDI Object Handles - Font, Region, Palette, Pen, Brush, Bitmap, Device Context, ...<br/>

<br/>

#### Listing Kernel Handles/Objects Using Process Explorer ####
* Download and launch [Process Explorer](https://sysinternals.com/downloads/Process-Explorer) (a Microsoft / SysInternals tool).
* Ensure Administrator mode: File > Show Details for All Processes (_if available, else it's already Administrator._)
* View > Show Unnamed Handles and Mappings = ON
* View > Show Processes From All Users = ON (_optional_)
* View > Select Columns > Process Performance tab > Handle Count = ON (_Kernel Object Handle Count_)
* View > Select Columns > Process Memory tab > GDI Objects = ON, USER Objects = ON
* View > Select Columns > Handle tab > _Enable All Column Options_ > OK
* Select the process of interest.
* Press Ctrl+H (_Handles Pane: Kernel Objects_)
* Dbl-click a handle of interest for additional info.

![Process Explorer Kernel Handles](https://github.com/microsoft/MSO-Scripts/assets/48113725/576b92ae-b8e4-4b5a-bc4d-90d7715c9f68)<br/>
Process Explorer Kernel Handles

<br/>

### See Also: ###

* [Pushing the Limits of Windows: Handles](https://techcommunity.microsoft.com/t5/windows-blog-archive/pushing-the-limits-of-windows-handles/ba-p/723848)
* [Pushing the Limits of Windows: User Objects](https://techcommunity.microsoft.com/t5/windows-blog-archive/pushing-the-limits-of-windows-user-and-gdi-objects-8211-part-1/ba-p/723881)
* [Pushing the Limits of Windows: GDI Objects](https://techcommunity.microsoft.com/t5/windows-blog-archive/pushing-the-limits-of-windows-user-and-gdi-objects-8211-part-2/ba-p/723897)
