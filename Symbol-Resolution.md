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

[Public, Stripped Office Symbols](https://msrc.microsoft.com/blog/2022/08/microsoft-office-to-publish-symbols-starting-august-2022/)

## Managed Code: C#, Common Language Runtime (CLR), .NET ##
#### <u>Short Story</u> ####
In MSO-Scripts, the **-CLR** switch, used with the _Start_ command, does all of the work to enable symbol resolution for Managed Code.

#### <u>Long Story</u> ####
Three steps produce symbolic call stacks for Managed Code:
1. [ETW providers](https://learn.microsoft.com/en-us/dotnet/framework/performance/clr-etw-events) within the [Common Language Runtime](https://learn.microsoft.com/en-us/dotnet/standard/clr) (CLR) produce the tables required to map code addresses to symbolic names.<br/>
(_In MSO-Scripts, see: WPRP\CLR.wprp_)
2. [WPR generates symbol files](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/loading-symbols#managed-symbols) corresponding to .NET (CLR/C#) modules. _Since this process can be slow, MSO-Scripts disables it when possible [via -SkipPDBGen](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/wpr-command-line-options#syntax-3)._
3. WPA gathers the raw execution stacks and CLR symbolic data tables from the trace file to produce symbolic call stacks.

With the **-CLR** switch, MSO-Scripts enables these mechanisms to facilitate analyzing Managed Code. (Otherwise they are disabled, as they can be rather resource-intensive.)

## JavaScript: Chromium (Chrome, Edge, WebView2), Chakra (IE, WebView) ##
#### <u>Short Story</u> ####
In MSO-Scripts, the **-JS** switch, used with the _Start_ command, does most of the work to enable symbol resolution for JavaScript.<br/>
You may also need to pass certain command-line switches to the app itself.

#### <u>Long Story</u> ####
Three steps produce symbolic call stacks for JavaScript:
1. ETW providers [TODO]() within the Chromium and Chakra JavaScript engines produce the tables required to map code address to symbolic names and script files.<br/>
(_In MSO-Scripts, see: WPRP\JS.wprp_)
2. For apps based on Chromium (Chrome, Edge, WebView2), certain command-line switches may need to be provided to the app itself to enable or enhance symbol resolution.  Apps based on Chakra (IE, WebView) do not need such switches.
3. WPA gathers the raw execution stacks and [JavaScript symbolic data tables](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/loading-symbols#javascript-symbols) from the trace file to produce symbolic call stacks.

#### <u>The Command-line Switches</u> ####
<!--
    In older versions of Edge/Chrome, capturing ETW stackwalks requires providing a switch: ~~js-flags=~~enable-etw-stack-walking
    Other switches make the stackwalks more readable, but may reduce performance: ~~no-short-builtin-calls ~~interpreted-frames-native-stack

    To enable ETW tracing in MSEdge.exe, first make sure that there are no running instances.
      TaskKill /im MSEdge.exe

    Then Start MSEdge with these cmdline switches:
      ~~js-flags="~~enable-etw-stack-walking ~~no-short-builtin-calls ~~interpreted-frames-native-stack"

    To enable ETW tracing in WebView2, set an environment variable (within the context of the current user):
    Using System Properties > Advanced > Environment Variables > User Variables (replacing '~' with '-'):
      Variable = WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS
      Value = ~~js-flags="~~enable-etw-stack-walking ~~no-short-builtin-calls ~~interpreted-frames-native-stack"
    Or from the Admin cmdline (replacing '~' with '-'):
      setx WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS "~~js-flags=\"~~enable-etw-stack-walking ~~no-short-builtin-calls ~~interpreted-frames-native-stack\""
TODO: Minification?
-->
