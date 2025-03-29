## Under Construction ##

## View Command: Windows Performance Analyzer (WPA) ##

### Time Inversions ###
_"Time inversion was detected in the trace. Aborting processing."_

A time inversion is an inconsistency within the time stamps of the ETW events.
Depending on the type of analysis, it's likely inconsequential, but it could show up as a substantial misrepresentation.

Solutions:
- Recreate the trace.
- OR: Add the switch -WarningAction:Silent to the View command: &nbsp; _MSO-Scripts_\\`TraceCPU View -WarningAction:Silent`
- OR: If launching WPA directly, add the -tti switch (Tolerate Time Inversions) before any -profile switches:<br/>
  `WPA <path>\MyTrace.etl -symbols -tti -profile <path>\MyProfile.wpaProfile`

### Lost Events ###
_"Event Tracing for Windows noticed that <u>#</u> events and <u>#</u> buffers were lost in this trace."_

Lost events or buffers indicates that not all of the ETW data collected could be included in the trace, usually because of a data bottleneck.
If the number of lost events is small (and zero lost buffers), then it is likely inconsequential, and you can choose 'Yes' to continue analyzing the trace.

Other Solutions:

- Recreate the trace with less system activity: fewer apps running, etc.
- OR: Capture the trace in Memory mode (MSO-Scripts: use `Start -Loop` , Raw WPR: omit `-FileMode`)
- OR: (_Advanced_) Increase the count of buffers for the corresponding [Collector definition](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/1-collector-definitions) referenced by the active profile within the [WPR Profile (.wprp)](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/recording-profile-xml-reference):<br/>
`<SystemCollector Id=... > <Buffers Value="64"/> </SystemCollector>`<br/>
`<EventCollector Id=... > <Buffers Value="32"/> </EventCollector>`
- OR: Add the switch -WarningAction:Silent to the View command: &nbsp; _MSO-Scripts_\\`TraceCPU View -WarningAction:Silent`
- OR: If launching WPA directly, add the -tle switch (Tolerate Lost Events) before any -profile switches:<br/>
  `WPA <path>\MyTrace.etl -symbols -tle -profile <path>\MyProfile.wpaProfile`
- See Also: [WPR - How to Avoid Lost Events](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpr-how-to-topics#avoid-lost-events)

> [!TIP]
> To see the number of lost events &amp; buffers from within WPA:<br/>
> Trace > System Configuration > Traces > See: Number of Lost Buffers / Events
