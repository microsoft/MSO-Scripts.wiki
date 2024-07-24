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

> [!CAUTION]
> Because of its high data logging rate, **do not run this script for more than a minute or two** without adding a limiting switch:<br/>
> `-Lean` : CPU samples only, no stackwalk.<br/>
> `-Lite` : CPU samples only, with stackwalk.<br/>
> `-Hang` : Stackwalk all threads at Start and Stop.<br/>
> `-Loop` : Record only the last few minutes (circular tracing buffer).

![CPU Samples Table](https://github.com/user-attachments/assets/949b0831-1a79-48e7-82c4-af25685ad4e3)<br/>
The CPU Samples Chart/Table answers the question: **Why is the CPU running?**

**<u>Legend</u>**<br/>
**Count:** The number of 1 ms CPU samples seen running on that thread with that call stack.<br/>
**Weight:** A more accurate accounting of CPU time, closer to the number of CPU-milliseconds consumed by that thread with that call stack.<br/>
**Thread Start Module/Function:** Identifies the [ThreadProc](https://docs.microsoft.com/en-us/previous-versions/windows/desktop/legacy/ms686736(v=vs.85)) of each executing thread.<br/>
**Stack:** the expandable aggregation of execution call stacks.

> [!TIP]
> The first/main thread of the process has Module = *.exe [eg. Excel.exe], and its call stack contains the function *WinMain*.<br/>
> To apply predefined labels to each thread, use [the View Editor (Ctrl+E)](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/view-editor) to enable the [Stack Tag](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/stack-tags) column.

> [!NOTE]
> Each sample event records a stackwalk (except with `-Lean`) and the execution location (code address / module).<br/>
> To view the concentration of the most active functions / modules, independent of the callers:<br/>
> In WPA, the CPU Samples tab, use [the View Editor (Ctrl+E)](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/view-editor) to turn off the "Stack" column, and turn on the "Module" and "Function" columns.

<br/>

### Wait Analysis ###

Every time a thread switches in or out (gets scheduled or blocked), the execution state and call stack are captured in the trace.
In the Windows Performance Analyzer (WPA) we can tell where and why each thread blocked / switched out, how long it stayed switched out, and what event allowed it to switch back in.

![CPU-WaitAnalysis-Table](https://github.com/user-attachments/assets/ecc36e5a-30bb-4d8f-95a6-5dae90d1cdd0)<br/>
The Wait Analysis Chart/Table answers the question: **Why is the CPU NOT running?**

**<u>Legend</u>**<br/>
**New Process/Thread:** The thread which was blocked / switched out, but is now unblocked / switching back in.<br/>
**Ready(ing) Process/Thread:** The thread which triggered the event that allowed the New Thread to unblock and switch back in.<br/>
**Thread Start Module/Function:** Identifies the [ThreadProc](https://docs.microsoft.com/en-us/previous-versions/windows/desktop/legacy/ms686736(v=vs.85)) of each thread.<br/>
**New Thread Stack:** The call stack(s) where the New Thread had been blocked.<br/>
**Ready Thread Stack:** The call stack(s) where the Ready Thread executed that allowed the New Thread to unblock (eg. SetEvent, LeaveCriticalSection, etc.).<br/>
**Wait (ms) <sub>Sum</sub> :** The amount of time the New Thread spent blocked / switched out.<br/>
**Wait (ms) <sub>Max</sub> :** The amount of time of the longest single Wait period for the New Thread.<br/>
**Count: Waits:** The number of times that the New Thread blocked / waited.<br/>
**Count:** A super-set of "Count: Waits" which also includes the number of times the New Thread was preempted.<br/>
**Ready (ms) <sub>Sum</sub> :** The amount of time the New Thread spent not blocked, but was ready to be scheduled.<br/>
**Ready (ms) <sub>Max</sub> :** The amount of time of the longest single period where the New Thread was not blocked, but was ready to be scheduled.

<br/>

**Lifecycle of a Thread**<br/>
<img src="https://github.com/user-attachments/assets/d5ad581c-4925-4eed-a3b0-7566f6424e02" width="65%" /><br/>
The **"New" Thread** is transitioning from _Waiting → Ready → Scheduled/Running._<br/>
The **"Ready" Thread** signaled/released the **"New" Thread** to enter the _Ready_ state.

<br/>

<br/>

![Reveal Blocker](https://github.com/user-attachments/assets/c69ef9ab-84d3-40ed-b4b4-d1372ae7299c)<br/>
Expand the selection to reveal the blocking call.

<br/>

### <u>Deep Dive</u> ###

* [CPU Analysis in WPA](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/cpu-analysis)
* [CPU Scheduling and Threads](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/optimizing-performance-and-responsiveness#cpu-scheduling-and-threads)
* [Understanding Critical Path and Wait Analysis](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/optimizing-performance-and-responsiveness-exercise-3)
* [Critical Path Analysis with Windows Performance Analyzer](https://learn.microsoft.com/en-us/shows/defrag-tools/156-critical-path-analysis-windows-performance-analyzer) - Video
