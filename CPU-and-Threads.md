## Under Construction ##

Why is the CPU running? ... And why is it not?

## <u>The Short Story</u> ##

**Why is the CPU running?**
* Every 1 ms (configurable) ETW samples the execution address of every running thread.
* It also captures a stackwalk at each thread's execution point (optional).
* The Windows Performance Analyzer (WPA) aggregates the samples to reveal the most active code paths.

**Why is the CPU _not_ running?**
* Each time a thread becomes blocked (waiting) or unblocked, ETW logs the execution context and time stamp.
* It also captures a stackwalk at the execution point of the unblocking and releasing threads.
* WPA aggregates the traced events to reveal the blocking and releasing code paths.

**Why is the application blocked/frozen?**
* ETW is able to _run down_ all threads on the system and capture a stackwalk of each execution context, running or blocked.
* WPA exposes the context and the execution stack for every thread, both at the beginning and at the end of the trace.

## <u>Quick Start</u> ##
  * Download and unzip [MSO-Scripts](../archive/refs/heads/main.zip).<br/>
  * _MSO-Scripts_\\`TraceCPU Start [-Lean] [-Lite] [-Hang]`<br/>
  _Exercise the application/scenario._
  * _MSO-Scripts_\\`TraceCPU Stop [-Hang]`
  * _MSO-Scripts_\\`TraceCPU View [-Hang]`

  Options for reduced data collection:<br/>
  &nbsp; &nbsp; `-Lean` : CPU samples only, no stackwalk.<br/>
  &nbsp; &nbsp; `-Lite` : CPU samples only, with stackwalk.<br/>
  &nbsp; &nbsp; `-Hang` : Stackwalk all threads at Start and Stop. (May be slow to Start and to Stop with a high system thread count.)

  List all options:
  * _MSO-Scripts_\\`TraceCPU -?`

## <u>The Long Story</u> ##

### CPU Execution Sampling ###

At every 1 ms interval ([configurable](https://docs.microsoft.com/en-us/windows-hardware/test/wpt/wpr-command-line-options#profint)), a snapshot is captured of each of the Logical CPUs: the execution context (process, thread, module, function), with call stacks.
The Windows Performance Analyzer (WPA) aggregates these together to reveal the most active code paths.

![CPU Samples Table](https://github.com/user-attachments/assets/949b0831-1a79-48e7-82c4-af25685ad4e3)<br/>
The CPU Samples Chart/Table answers the question: **Why is the CPU running?**

**<u>Legend</u>**<br/>
**Count:** The number of 1 ms CPU samples seen running on that thread with that call stack.<br/>
**Weight:** A more accurate accounting of CPU time, closer to the number of CPU-milliseconds consumed by that thread with that call stack.<br/>
**Thread Start Module/Function:** Identifies the [ThreadProc](https://docs.microsoft.com/en-us/previous-versions/windows/desktop/legacy/ms686736(v=vs.85)) of each executing thread.<br/>
**Stack:** the expandable aggregation of execution call stacks.

> [!TIP]
> The first/main thread of the process has Module = *.exe [eg. Excel.exe], and its call stack contains the function *WinMain*.<br/>
> Use [the View Editor (Ctrl+E)](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/view-editor) to enable the [Stack Tag](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/stack-tags) column to apply predefined labels to each thread.

> [!CAUTION]
> Because of its high data logging rate, **do not run this script for more than a minute or two** without adding a limiting switch:
> -Lean, -Lite, -Hang

> [!NOTE]
> At each sample event a stackwalk (optional) and a location (module, code address) are recorded.<br/>
> To view the concentration of active code, independent of the callers:<br/>
> In WPA, CPU Samples tab, use [the View Editor (Ctrl+E)](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/view-editor) to turn off the "Stack" column, and turn on the "Module" and "Function" columns.

<br/>

### Wait Analysis ###

![CPU-WaitAnalysis-Table](https://github.com/user-attachments/assets/ecc36e5a-30bb-4d8f-95a6-5dae90d1cdd0)<br/>
The Wait Analysis Chart/Table answers the question: **Why is the CPU NOT running?**

<br/>

![Reveal Blocker](https://github.com/user-attachments/assets/c69ef9ab-84d3-40ed-b4b4-d1372ae7299c)<br/>
Expand the selection to reveal the blocking call.

<br/>

### <u>Deep Dive</u> ###

* [CPU Analysis in WPA](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/cpu-analysis)
* [CPU Scheduling and Threads](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/optimizing-performance-and-responsiveness#cpu-scheduling-and-threads)
* [Understanding Critical Path and Wait Analysis](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/optimizing-performance-and-responsiveness-exercise-3)
* [Critical Path Analysis with Windows Performance Analyzer](https://learn.microsoft.com/en-us/shows/defrag-tools/156-critical-path-analysis-windows-performance-analyzer) - Video
