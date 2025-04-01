_MSO-Scripts is designed to recognize and handle most problems that may arise. Others are documented here._

## View Command: Windows Performance Analyzer (WPA) ##
<i>Once WPA is launched, its warnings/errors are not visible to MSO-Scripts.</i>

<a name="tti" />

### Time Inversions ###
WPA reports this error: _"Time inversion was detected in the trace. Aborting processing."_

A time inversion is an inconsistency within the time stamps of the ETW events.
Depending on the type of analysis, it's likely inconsequential, but it could show up as a substantial misrepresentation.

Solutions:
- Recreate the trace.
- OR: Suppress the error with the switch -WarningAction:Silent : &nbsp; _MSO-Scripts_\\`TraceCPU View -WarningAction:Silent`
- OR: If launching WPA directly, add the -tti switch (Tolerate Time Inversions) before any -profile switches:<br/>
  `WPA <path>\MyTrace.etl -symbols -tti -profile <path>\MyProfile.wpaProfile`

<a name="tle" />

### Lost Events ###
WPA warns: _"Event Tracing for Windows noticed that <u>#</u> events and <u>#</u> buffers were lost in this trace."_

Having lost events or buffers means that not all of the ETW data collected could be included in the trace, usually because of a data bottleneck.
If the number of lost events is small (and zero lost buffers), then it is likely inconsequential, and you can choose 'Yes' to continue analyzing the trace.

Other Solutions:

- Recreate the trace with less system activity: fewer apps running, etc.
- OR: Capture the trace using a recording profile with reduced data logging.<br/>
  (MSO-Scripts, use -Lean or -Lite: `TraceCPU Start -Lite`)
- OR: Capture the trace in [Memory mode](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/logging-mode).<br/>
  (MSO-Scripts, Start with -Loop: `TraceCPU Start -Loop` , Raw WPR: omit `-FileMode`)
- OR: Suppress the alert with the switch -WarningAction:Silent : &nbsp; `TraceCPU View -WarningAction:Silent`
- OR: If launching the WPA viewer directly, add the -tle switch (Tolerate Lost Events) before any -profile switches:<br/>
  `WPA <path>\MyTrace.etl -symbols -tle -profile <path>\MyProfile.wpaProfile`
- OR: (_Advanced_) Increase the count of buffers for the corresponding [Collector definition](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/1-collector-definitions) referenced by [the active profile](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/3-profile-definitions) within the [WPR Profile (.wprp)](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/recording-profile-xml-reference) file.
(This will also increase the amount of logging data retained when running in [Memory mode](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/logging-mode).)<br/>
Here is an example of how to track down and increase the size of the data collector when using the TraceCPU script:<br>
> - Start the ETW tracing session using Verbose mode: `TraceCPU Start -Verbose`<br/>
  Observe the WPR Profiles referenced. Look for: &nbsp; WPR -Start _path_\\<u>_file.wprp_</u>!<u>_profile_</u> ...
> - Capture the verbose status of the ETW tracing session: `TraceCPU Status -Verbose`<br/>
  Which Collector Name has a non-zero "Events Lost"? ...System Collector or ...Event Collector?<br>
> - Stop or Cancel the ETW tracing session: `TraceCPU Cancel`<br/>
> - Increase (double) the buffer count of either the `<SystemCollector`> or the `<EventCollector`> referenced by the _profile_ in _file_.wprp.<br/>
&nbsp; `<SystemCollector Id=... > <Buffers Value="64"/> </SystemCollector>`<br/>
&nbsp; `<EventCollector Id=... > <Buffers Value="32"/> </EventCollector>`<br/>
(_Each buffer is configured to consume 1024 KB = 1 MB of memory._)
> - Repeat the above steps until you've (mostly) eliminated the lost events.

> [!TIP]
> To see the number of lost events &amp; buffers from within WPA:<br/>
> Trace > System Configuration > Traces > See: Number of Lost Buffers / Events

**See Also:** [WPR - How to Avoid Lost Events](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpr-how-to-topics#avoid-lost-events)
