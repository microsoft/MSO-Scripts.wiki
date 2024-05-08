Many [tools](https://learn.microsoft.com/en-us/sysinternals/downloads/process-utilities) can reveal the resource usage of an app.<br/>
_But why_ is that app so resource hungry?<br/>
What code / component / feature is responsible?

Windows Event Tracing is able to capture _[call stacks](https://www.techopedia.com/definition/25586/call-stack-c)_: the paths of code execution at each resource-consuming event.

"**Symbol Resolution**" is the mechanism for giving human readable (!) names to each bit of code along those execution paths.<br/>
This is how you can attribute system resource usage, as well as time lapses, to specific code.  (_Time is also a resource!_)

The symbol resolution mechanisms differ, depending on the type of code that is executing.

## Native Code: C++, C, Assembly ##
#### <u>Short Story</u> ####

#### <u>Long Story</u> ####

[Public, Stripped Office Symbols](https://msrc.microsoft.com/blog/2022/08/microsoft-office-to-publish-symbols-starting-august-2022/) <br/>
[Symbol Support](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/xperf/symbol-support)

## Managed Code: C#, Common Language Runtime (CLR), .NET ##
#### <u>Short Story</u> ####
In MSO-Scripts, the **-CLR** switch, used with the _Start_ command, does all of the work to enable symbol resolution for Managed Code.

#### <u>Long Story</u> ####
Three steps produce symbolic call stacks for Managed Code:
1. [ETW providers](https://learn.microsoft.com/en-us/dotnet/framework/performance/clr-etw-events) within the [Common Language Runtime](https://learn.microsoft.com/en-us/dotnet/standard/clr) (CLR) produce the tables required to map code addresses to symbolic names. &nbsp; (_In MSO-Scripts, see: WPRP\CLR.wprp_)
2. [WPR generates symbol files](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/loading-symbols#managed-symbols) corresponding to .NET (CLR/C#) modules. _Since this process can be slow, MSO-Scripts disables it when possible [via -SkipPDBGen](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpr-command-line-options#syntax-3)._
3. WPA gathers the raw execution stacks and CLR symbolic data tables from the trace file to produce symbolic call stacks.

With the **-CLR** switch, MSO-Scripts enables these mechanisms to facilitate analyzing Managed Code. (Otherwise they are disabled, as they can be rather resource-intensive.)

## JavaScript: Chromium (Chrome, Edge, WebView2), Chakra (IE, WebView) ##
#### <u>Short Story</u> ####
In MSO-Scripts, the **-JS** switch, used with the _Start_ command, does most of the work to enable symbol resolution for JavaScript.<br/>
You may also need to pass certain command-line switches to the app itself.

#### <u>Long Story</u> ####
Three steps produce symbolic call stacks for JavaScript:
1. ETW providers within the Chromium/V8 and Chakra JavaScript engines produce the tables required to map code address to symbolic names and script files. &nbsp; (_In MSO-Scripts, see: WPRP\JS.wprp_)
2. For apps based on Chromium (Chrome, Edge, WebView2), [certain command-line switches](https://blogs.igalia.com/dape/2022/11/29/native-call-stack-profiling-2-3-event-tracing-for-windows-and-chromium/) may need to be provided to the app itself to enable or enhance symbol resolution.  Apps based on Chakra (IE, WebView) do not need such switches.
3. WPA gathers the raw execution stacks and [JavaScript symbolic data tables](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/loading-symbols#javascript-symbols) from the trace file to produce symbolic call stacks.

#### <u>The Command-line Switches</u> ####
In some (older?) versions of Edge/Chrome, enabling symbolic stacks requires a command-line switch:<br/>
`--js-flags=--enable-etw-stack-walking`

Other switches make the symbols more readable, but may reduce runtime performance:<br/>
`--no-short-builtin-calls --interpreted-frames-native-stack`

To enable ETW tracing in MSEdge or Chrome:
1. Make sure that there are no running instances: `TaskKill /im MSEdge.exe`
2. Then Start MSEdge (or Chrome) with these added command-line switches:<br/>
&nbsp; &nbsp; `--js-flags="--enable-etw-stack-walking --no-short-builtin-calls --interpreted-frames-native-stack"`

To enable ETW tracing in WebView2, set an environment variable:
1. Run: sysdm.cpl
2. Advanced Tab > Environment Variables > System Variables > New...
3. Enter:<br/>
&nbsp; &nbsp; `Variable Name = WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS`<br/>
&nbsp; &nbsp; `Variable Value = --js-flags="--enable-etw-stack-walking --no-short-builtin-calls --interpreted-frames-native-stack"`<br/>

Or from a CMD prompt:<br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `setx WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS "--js-flags=\"--enable-etw-stack-walking --no-short-builtin-calls --interpreted-frames-native-stack\""`

<!--
TODO: Minification?
-->
