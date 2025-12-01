#### Why is the CPU running? ... And why is it not? ####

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
  * Either download and unzip [a recent Release](../releases), or clone the Repository: [`<> Code ↓`](..)<br/>
  * _MSO-Scripts_\\`TraceCPU Start [-Lean] [-Lite] [-Hang] [-Loop]`<br/>
  _Exercise the application/scenario._
  * _MSO-Scripts_\\`TraceCPU Stop [-Hang]`
  * _MSO-Scripts_\\`TraceCPU View [-Hang]`

  Options for reduced data collection:<br/>
  &nbsp; &nbsp; `-Lean` : CPU samples only, no stackwalk.<br/>
  &nbsp; &nbsp; `-Lite` : CPU samples only, with stackwalk.<br/>
  &nbsp; &nbsp; `-Hang` : Stackwalk all threads at Start and Stop. (May be slow to Start and to Stop with lots of threads.)<br/>
  &nbsp; &nbsp; `-Loop` : Record only the last few minutes of activity (circular tracing buffer).

  List all options:
  * _MSO-Scripts_\\`TraceCPU -?`

> [!IMPORTANT]
> If the PowerShell script does not run, you can instead run the Batch script:<br/>
> _MSO-Scripts_\\`TraceCPU.BAT ...`<br/>
> See: [What if I can't run PowerShell scripts in my environment?](Frequently-Asked-Questions#policy)

> [!TIP]
> You can also trace system activity during Windows start-up or shutdown. See: [Analyze Windows Boot](Analyze-Windows-Boot) / [Shutdown](Analyze-Windows-Boot#shutdown)

<br/>

## <u>The Long Story</u> ##

<a name="sampling" />

### CPU Execution Sampling ###

At every 1 ms interval ([configurable](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpr-command-line-options#profint)), a snapshot is captured of each of the [Logical CPUs](https://techcommunity.microsoft.com/blog/coreinfrastructureandsecurityblog/windows-server-and-processor-cores-part-1/255668#:~:text=Cores%20and%20logical%20processors%20from%20HT%20are%20two%20different%20things): the execution context (process, thread, module, function), with call stacks.
The Windows Performance Analyzer (WPA) aggregates these together to reveal the most active code paths.

> [!CAUTION]
> Because of its high data logging rate, **do not run this script for more than a minute or two** without adding a limiting switch:<br/>
> `-Lean` : CPU samples only, no stackwalk.<br/>
> `-Lite` : CPU samples only, with stackwalk.<br/>
> `-Hang` : Stackwalk all threads at Start and Stop.<br/>
> `-Loop` : Record only the last few minutes (circular tracing buffer).<br/>
> <br/>
> Also, you can adjust the [CPU sample interval](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpr-command-line-options#profint) from its default 1 ms:<br/>
> `WPR -SetProfInt <Interval in ms * 10,000>`<br/>
> The interval value can be 1221 - 100,000,000 (i.e. ⅛ ms - 10,000 ms), limited by hardware.<br/>
> Confirm the new CPU sample interval:<br/>
> `WPR -ProfInt`<br/>
> Reset the CPU sample interval to 1 ms:<br/>
> `WPR -ResetProfInt`<br/>

**WPA's CPU Sample Table**<br/>
![CPU Samples Table](https://github.com/user-attachments/assets/949b0831-1a79-48e7-82c4-af25685ad4e3)<br/>
The CPU Samples Chart/Table answers the question: **Why is the CPU running?**

**<u>Legend</u>**<br/>
**Count:** The number of 1 ms CPU samples seen running on that thread with that call stack.<br/>
**Weight:** A more accurate accounting of CPU time, closer to the number of CPU-milliseconds consumed by that thread with that call stack.<br/>
**Thread Start Module/Function:** Identifies the [ThreadProc](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/legacy/ms686736(v=vs.85)) of each executing thread.<br/>
**Stack:** the expandable aggregation of execution call stacks.

> [!TIP]
> To apply predefined labels to each thread, use [the View Editor (Ctrl+E)](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/view-editor)
> to enable the [Stack Tag](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/stack-tags) column.<br/>
> Note that the first/main thread of the process has Module = \*.exe [eg. Excel.exe], and (for Native code) its call stack contains the function \*WinMain\*.

> [!NOTE]
> Each sample event records both a stackwalk (except with `-Lean`) and the execution location (code address / module).<br/>
> To view the concentration of the most active functions / modules, even without stackwalks:
> * In WPA, the CPU Samples tab (top chart/table), open [the View Editor (Ctrl+E)](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/view-editor).
> * Turn off the 'Stack' column.
> * Turn on the 'Module' and 'Function' columns.<br/>
> OR
> * Simply scroll to the bottom of the "CPU Samples" tab to find the bottom chart/table: "CPU Usage (Sampled) &nbsp; Samples by Source/Line"

<br/>

<a name="wait-analysis" />

### Wait Analysis ###

Every time a thread switches becomes blocked (enters the _Wait_ state) or gets unblocked (enters the _Ready_ state), the execution state and stackwalk are captured in the trace.
In the Windows Performance Analyzer (WPA) we can tell where and why each thread blocked / switched out, how long it stayed switched out, and what event allowed it to switch back in.

![CPU-WaitAnalysis-Table](https://github.com/user-attachments/assets/ecc36e5a-30bb-4d8f-95a6-5dae90d1cdd0)<br/>
The Wait Analysis Chart/Table answers the question: **Why is the CPU NOT running?**

**<u>Legend</u>**<br/>
**New Process/Thread:** The thread which was blocked / switched out, but is now unblocked / switching back in.<br/>
**Ready(ing) Process/Thread:** The thread which triggered the event allowing the **New Thread** to unblock and switch in.<br/>
**Thread Start Module/Function:** Identifies the [ThreadProc](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/legacy/ms686736(v=vs.85)) of each thread.<br/>
**New Thread Stack:** The call stack(s) where the **New Thread** had been blocked.<br/>
**Ready Thread Stack:** The call stack(s) where the **Ready Thread** executed that allowed the **New Thread** to unblock (eg. SetEvent, LeaveCriticalSection, etc.).<br/>
**Wait (ms) <sub>Sum</sub> :** The amount of time the **New Thread** spent blocked / switched out.<br/>
**Wait (ms) <sub>Max</sub> :** The longest single Wait period for the **New Thread**.<br/>
**Count: Waits:** The number of times that the **New Thread** blocked / waited.<br/>
**Count:** A super-set of "Count: Waits" which also includes the number of times the **New Thread** was preempted.<br/>
**Ready (ms) <sub>Sum</sub> :** The amount of time the **New Thread** spent not blocked, but was ready to be scheduled.<br/>
**Ready (ms) <sub>Max</sub> :** The longest single time period where the **New Thread** was not blocked, but was ready to be scheduled.

<br/>

<a name="thread-lifecycle" />

**Lifecycle of a Thread**<br/>
<img src="https://github.com/user-attachments/assets/d5ad581c-4925-4eed-a3b0-7566f6424e02" width="800px" /><br/>
The **New Thread** (represented here) transitions from _Waiting → Ready → Scheduled/Running._<br/>
(_It is the "**New** Thread" because it has newly entered the pool of schedulable threads._}<br/>
The **Ready(ing) Thread** signals/releases the **New Thread** to enter the **_Ready_** state.

<br/>

<a name="blocking" />

### Diagnose Blocking/Waiting Code ###

**Q:** Why was that thread blocked, consuming no CPU and making no progress (until it eventually unblocked)!?<br/>
**A:** Use WPA to do the Wait Analysis, step-by-step:

1. Filter to the process and thread of interest:
   1. Select the Wait Analysis tab.
   2. Right-click on your process of interest and _Filter to Selection._
   3. Identify the New Thread of interest by its [ThreadProc](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/legacy/ms686736(v=vs.85)) (New Thread Start Module/Function)<br/>
   or by its Stack Tag (turn on the New Thread Stack Tag column).<br/>
   Right-click that row and _Filter to Selection._
   4. Give yourself some more room: Shrink or turn off the columns to the left of New Thread Stack.

2. Zoom the timeline chart to the time range of interest (optional):
   1. Identify the begin/end time of interest.<br/>
   Example 1:<br/>
   &nbsp; In the table, find and select the function which begins idle processing. (Everything before that is app-launch.)<br/>
   &nbsp; In the timeline chart, click-drag the cursor to select the app-launch time range before the idle processing.<br/>
   Example 2:<br/>
   &nbsp; In the table find and select some other long-running function of interest.<br/>
   &nbsp; The graph/chart will select its time range, highlighted in light-blue.
   2. Right click within the light blue selection of the graph/chart and choose Zoom.<br/>
   ![WPA Select Chart](https://github.com/user-attachments/assets/ab4edf14-ac59-420c-8eeb-9fb9e02885e5)<br/>

3. Expand the call stack to reveal the blocking code.
   1. Make sure that the table is sorted descending by the 'Wait (ms) <sub>Max</sub>' column.
   - The 'Wait (ms) <sub>Sum</sub>' column shows the sum of the time that the thread blocked under that call stack.
   - The 'Wait (ms) <sub>Max</sub>' column shows the longest individual blocking occurrence under that call stack.
   - The 'Count: Waits' column shows the total number of blocking occurrences under that call stack.
   2. Select a row / function of interest, and press the right-arrow key on the keyboard until the selection stops moving.
   3. Observe the Ready Thread Stack to find the code which unblocked the New Thread, ex: LeaveCriticalSection, SetEvent, etc.

   <br/>![Reveal Blocker](https://github.com/user-attachments/assets/c69ef9ab-84d3-40ed-b4b4-d1372ae7299c)<br/>
   Expand the selection to reveal the blocking call.

4. Move to the next largest blocking code.<br/>
   Once a blocking call has been analyzed, either filter it out or annotate it away:
   * Filter it out: Right-click a row of the blocking stack and choose: Filter Out Selection
   * [Annotate it away](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/annotations#legacy-annotation): Right-click a row of the blocking stack and choose: Annotate Selection > Legacy Annotate > _Give it a label._

5. Return to step 3 ↑ to reveal another section of blocking code.

Find additional analysis tips here: [Getting Started with the Windows Performance Analyzer (WPA)](https://devblogs.microsoft.com/performance-diagnostics/wpa-intro/)

> [!NOTE]
> When you see "Dpc" ([Delayed/Deferred Procedure Call](https://en.wikipedia.org/wiki/Deferred_Procedure_Call))
> or "Apc" ([Asynchronous Procedure Call](https://learn.microsoft.com/en-us/windows/win32/sync/asynchronous-procedure-calls)) in any Stack column,
> it is work being injected into that thread, usually by the Kernel.

<br/>

<a name="deadlocks" />

### Expose Deadlocks ###

TraceCPU captures (usually) a rundown of stackwalks for all threads at the start and end of each tracing session.
Therefore, if you suspect that a thread was blocked/deadlocked at the start or end of the trace, examine its Start Rundown or End Rundown Stack.
To do this ensure WPA's 'Thread Info' tab is open. (This is automatic if you launched WPA with: `TraceCPU View -Hang` )

To manually [open the WPA View Profile](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/apply-a-view-profile) for 'Thread Info':
1. In WPA: Profiles > Apply... > Browse... > _MSO-Scripts_\WPAP\Threads.wpaProfile
2. In WPA's [View Editor (Ctrl+E)](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/view-editor):
   - Enable the columns: <u>Start</u> Rundown Stack/Tag (and the intervening Thread ID?)
   - OR enable the columns: <u>End</u> Rundown Stack/Tag, etc.
3. Find the Process, Thread, and the deadlocked(?) thread's stackwalk of interest.

> [!NOTE]
> * To trace _only_ stackwalks for Thread Rundown and Process/Thread Creation, run: `TraceCPU Start -Hang`
> * Otherwise, TraceCPU may NOT capture a start/end rundown of thread stackwalks when the number of threads on the system exceeds 2500, or when the thread count for any process exceeds 500. When this happens, it will warn you. Close as many apps as possible and try again.
> * WPR requires between 0.1 and 400 ms to capture the rundown stackwalk of each thread.<br/>
  The 400 ms value is a default limit controlled by this registry value (REG_DWORD in ms): 
  `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\WMI\Trace!StackCaptureTimeout`<br/>
  Reducing this value to below 400 will increase the system thread count threshold limit for this tracing script.
> * The 'Creation Stack/Tag' columns ('Thread Info' tab) also reveal the stackwalk of the call to CreateThread (from within some other thread) which launched the selected thread.

<br/>

<a name="deep-dive" />

### <u>Deep Dive</u> ###

* [**Expose CPU &amp; Thread Activity on Windows with TraceCPU**](https://youtu.be/GZJNTDD2vo4) - Video
* [CPU Analysis in WPA](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/cpu-analysis)
* [CPU Scheduling and Threads](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/optimizing-performance-and-responsiveness#cpu-scheduling-and-threads)
* [Understanding Critical Path and Wait Analysis](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/optimizing-performance-and-responsiveness-exercise-3)
* [Understanding Lock Contention in WPA](https://techcommunity.microsoft.com/blog/askperf/understanding-lock-contention-in-windows-performance-analyzer-wpa/3507387)
* [Critical Path Analysis with WPA: Defrag Tools #156](https://learn.microsoft.com/en-us/shows/defrag-tools/156-critical-path-analysis-windows-performance-analyzer) - Video
* [CPU Analysis: Defrag Tools #42](https://learn.microsoft.com/en-us/shows/defrag-tools/42-wpt-cpu-analysis) - Video
* [Windows Performance Analyzer (WPA) Usage Guide](https://github.com/microsoft/terminal/wiki/Windows-Performance-Analyzer-(WPA)-Usage-Guide)

<br/>

> [![MSO-Scripts: CPU Tracing](https://i.ytimg.com/vi/GZJNTDD2vo4/mqdefault.jpg)](https://youtu.be/GZJNTDD2vo4)<br/>
> &nbsp; &nbsp; &nbsp; **MSO-Scripts: CPU &amp; Thread Tracing** (_Video Link_)
