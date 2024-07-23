## Under Construction ##

Why is the CPU running? ... And why is it not?

### <u>The Short Story</u> ###

**Why is the CPU running?**
* Every 1 ms (configurable) ETW samples the execution address of every running thread.
* It also captures a stackwalk at each thread's execution point (optional).
* The Windows Performance Analyzer (WPA) aggregates the samples to reveal the most active code paths.

**Why is the CPU _not_ running?**
* Each time a thread becomes blocked or unblocked, ETW logs the execution context and time stamp.
* It also captures a stackwalk at the execution point of the unblocking and the releasing threads.
* WPA aggregates the traced events to reveal the blocking and releasing code paths.

### <u>Quick Start</u> ###
  * Download and unzip [MSO-Scripts](../archive/refs/heads/main.zip).<br/>
  * _MSO-Scripts_\\`TraceCPU Start [-Lean] [-Lite] [-Hang]`<br/>
  _Exercise the application/scenario._
  * _MSO-Scripts_\\`TraceCPU Stop`
  * _MSO-Scripts_\\`TraceCPU View [-Hang]`

  Options for reduced data collection:<br/>
  &nbsp; &nbsp; `-Lean` : CPU samples only, no stackwalk.<br/>
  &nbsp; &nbsp; `-Lite` : CPU samples only, with stackwalk.<br/>
  &nbsp; &nbsp; `-Hang` : Stackwalk all threads at Start and Stop. (May be slow to Start and to Stop with high system thread count.)

  List all options:
  * _MSO-Scripts_\\`TraceCPU -?`

### <u>The Long Story</u> ###

CPU-Samples-Table.jpg<br/>
CPU-WaitAnalysis-Table.jpg<br/>
RevealBlocker.jpg

### <u>Deep Dive</u> ###
* [CPU Analysis in WPA](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/cpu-analysis)
* [CPU Scheduling and Threads](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/optimizing-performance-and-responsiveness#cpu-scheduling-and-threads)
* [Understanding Critical Path and Wait Analysis](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/optimizing-performance-and-responsiveness-exercise-3)
* [Critical Path Analysis with Windows Performance Analyzer](https://learn.microsoft.com/en-us/shows/defrag-tools/156-critical-path-analysis-windows-performance-analyzer) - Video