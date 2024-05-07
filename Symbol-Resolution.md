Many [tools](https://learn.microsoft.com/en-us/sysinternals/downloads/process-utilities) can reveal the resource usage of an app.<br/>
_But why_ is that app so resource hungry?  (_Time is also a resource!_)<br/>
What code / component / feature is responsible?

Windows Event Tracing is able to capture _[call stacks](https://www.techopedia.com/definition/25586/call-stack-c)_: the paths of code execution at each resource-consuming event.

"**Symbol Resolution**" is the mechanism for giving human readable (!) names to each bit of code along those execution paths.<br/>
This is how you can attribute system resource usage, as well as time lapses, to specific code.

The symbol resolution mechanisms differ, depending on the type of code that is executing.

## Native Code: C++, C, Assembly ##
### Short Story ###

### Long Story ###




## Managed Code: C#, Common Language Runtime (CLR) ##
### Short Story ###
In MSO-Scripts, the -CLR switch, used with the _Start_ command, does all of the work to enable symbol resolution for managed code.

### Long Story ###

## JavaScript: Chromium (Edge, Chrome, WebView2), Chakra (IE, WebView) ##
### Short Story ###
In MSO-Scripts, the -JS switch, used with the _Start_ command, does most of the work to enable symbol resolution for JavaScript.<br/>
You may also need to pass certain command-line switches to the app itself.

### Long Story ###
