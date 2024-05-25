

### <u>Short Story</u> ###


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

### <u>Screenshots</u> ###