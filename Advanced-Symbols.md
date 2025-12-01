<a name="optimize"/>

## Speed Up Native Symbol Resolution ##

When a WPA table has enabled a _Stack_ column, most symbols may need to resolve before analysis can proceed.

**Q:** Why might it take a long time for WPA to resolve symbols?<br/>
_What's it doing!?_

**A:** WPA is doing the following:
1. Searching for hundreds of PDB symbol files (which may _still_ not exist)
2. Downloading large PDB files
3. Translating PDB files to [SymCache format](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/loading-symbols#symcache-path)
4. Finding / loading each SymCache file

<a name="fastsym" />

**Solutions:**
* Close as many apps as possible before capturing a trace.<br/>
_With less code active on the system, there will be fewer modules referenced once the trace is captured._
* Launch WPA (_View command_) with the **-FastSym** switch. _This eliminates the slowdown from steps 1-3 above._<br>
 &nbsp; &nbsp; `TraceCPU View -FastSym`<br/>
This works by launching WPA with: -symbols -symcacheonly<br/>
At the same time, a CMD window is launched (minimized) to _slowly_ download other native symbols in the background. (This requires [XPerf](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/windows-performance-toolkit-technical-reference) on the system.) _Then to force WPA to reload symbols, including those recently downloaded in the background, do: Trace > Load Symbols - turn off and on_
* Manually download native symbols:<br/>
Use [the GetSymbols† script](#get-symbols) to download symbols for all or specific modules referenced in a trace:<br/>
&nbsp; &nbsp; `BETA\GetSymbols.bat "<path>\MyTrace.etl" -v`<br/>
&nbsp; &nbsp; `BETA\GetSymbols.bat "<path>\MyTrace.etl" Module1.exe Module2.dll ...`<br/>
* Limit WPA to load symbols for just a few processes.<br/>
  In WPA: Trace > Configure Symbol Paths > Load Settings tab > Enable: Load symbols per the following restrictions:<br/>
  &nbsp; &nbsp; "Load symbols for the following processes:"<br/>
  &nbsp; &nbsp; _Add the binary names of the processes of interest: Excel.exe, PowerPnt.exe, WinWord.exe, etc._
* Windows Defender has been observed to scan and slow symbol downloads.<br/>
You can control this using the SymbolScan script:<br/>
&nbsp; &nbsp; - To exclude ETW symbol/trace files from Defender scans, run: `SymbolScan -Prevent`<br/>
&nbsp; &nbsp; - To restore Defender to scanning ETW symbol/trace files, run: `SymbolScan -Allow`<br/>
&nbsp; &nbsp; - To list ETW symbol/trace files excluded from Defender scans, run: `SymbolScan`<br/>
* Be patient! The second round is always faster, since most symbol files will have already been cached.

<a name="share"/>

## Share Symbols with Others ##
It may not be enough to share a .ETL trace file with colleagues if they don't have access to the same symbol files, such as when some of the referenced modules were built locally.

**<u>Solution 1</u>:** Embed the symbols within the trace file.
* Within WPA: Open the trace and load symbols. Make sure all symbols of interest are loaded, but you can exclude from loading (for efficiency) modules which may be extraneous: Trace > Configure Symbol Paths > Load Settings
* In WPA, select: File > Export Package<br/>
This creates [a .WPAPK file](https://docs.microsoft.com/en-us/windows-hardware/test/wpt/packaging-and-sharing-wpa-packages), which is a zipped archive of the .ETL trace, the .SymCache symbol files, and the .wpaProfile view configuration.
You load a .WPAPK file into WPA much like you would an ordinary .ETL file.<br/>
_NOTE: Those embedded symbols, once loaded into WPA, will also be available to other traces on the same machine thereafter._

**<u>Solution 2</u>:** Cache generated SymCache files to a common server share.
* Set up a commonly accessible UNC server share: \\\\centralserver\symcache
* Set that UNC share path as the shared cache store for SymCache files:<br/>
 &nbsp; &nbsp; - `set _NT_SYMCACHE_PATH = \\centralserver\symcache*<any_additional_paths>`<br/>
 &nbsp; &nbsp; - Within WPA: Trace > Configure Symbol Paths > SymCache > SymCache Generation Folder = \\\\centralserver\symcache

  Note that WPA also supports downloading SymCache files from an [http symcache server](https://learn.microsoft.com/en-us/samples/microsoft/symcache-server/symcache-server/) that you set up:<br/>
  `_NT_SYMCACHE_PATH = c:\symcache*http://OurSymCacheServer`

  You can manually transcode .PDB symbol files (emitted by the C/C++/ASM linker) to .SymCache format (used by WPA) using the SymCacheGen tool, available in the [ADK > Windows Performance Toolkit](https://aka.ms/ADK).

<a name="troubleshoot"/>

## Troubleshoot Symbol Resolution ##
On occasion you need more visibility into a trace's symbol information, perhaps to resolve symbol errors or to generate a module disassembly.

* For symbol resolution to work at all, the trace must be collected with [System Keywords](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/keyword--in-systemprovider-#remarks): **Loader, Process Thread**
  * To see the System Keywords of a running profile (for example): `TraceCPU Status -verbose`
  * Or to see the System Keywords of a particular, named WPR Profile: `WPR -ProfileDetails <path>\<Name>.wprp!<ProfileName>`<br/>
    For example: `WPR -ProfileDetails WPRP\CPU.wprp!CPU-Dispatch`
  * To see a list of available _ProfileNames_ within a WPR Profile: `WPR -Profiles <path>\<Name>.wprp`<br/>
    For example: `WPR -Profiles WPRP\CPU.wprp`
* WPA's **'Symbols Hub'** table (Windows menu) lists symbols found within the trace, filterable by name or by status.
* WPA's **'Images' (Modules)** table lists each module per process with detailed information.
* WPA does not launch, or is acting strangely: reset its caches.<br/>
Run the script: _MSO-Scripts_\\`ResetWPA [-All]`
* A very large symbol file failed to download. Could it have timed out?<br/>
Set the environment variable (in seconds): `set SYMSRV_HTTP_RECEIVE_TIMEOUT=240` OR `$Env:SYMSRV_HTTP_RECEIVE_TIMEOUT=240`
* [**GetSymbols†**](#get-symbols) finds and downloads symbol files (.PDB) of modules referenced within a given ETW Trace Log (.ETL), and converts them to SymCache format:
  * Run: _MSO-Scripts_\\`BETA\GetSymbols.bat /?`
* [**SymChk**](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/using-symchk) finds and downloads PDB symbol files for specific modules on your machine:
  * Get SymChk.exe : [Install _only_ the Windows WDK](https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk#download-icon-for-wdk-step-3-install-wdk).<br/>
Then find it at: `c:\Program Files (x86)\Windows Kits\10\Debuggers\x64`
  * Ensure the environment variable: [_NT_SYMBOL_PATH](https://learn.microsoft.com/en-us/windows/win32/debug/using-symsrv#setting-the-symbol-path)<br/>
    Example: _NT_SYMBOL_PATH = `cache*c:\symbols;srv*https://msdl.microsoft.com/download/symbols`
  * Run: `SymChk "<path>\<module>" /v /od`<br/>
* See also: [Symbol Folder Tools: Defrag Tools Video #89](https://learn.microsoft.com/en-us/shows/defrag-tools/89-symbol-folder-tools)

> [!NOTE]
> For the C/C++/ASM linker to emit .PDB symbol files [requires certain switches](Symbol-Resolution#pdb).<br/>
> Even then, symbol names in _highly optimized_ code are notoriously difficult to resolve unambiguously.<br/>
> This is why symbolic stack walks (call stacks) may occasionally include function names which appear to make no sense.

<a name='imageid'/>

### Missing ImageId event ###
  All I see in the Stack column is:&nbsp; _MyModule_!`<Missing ImageId event>`<br/>
  **Q:** Why does this happen, and how can I fix it!?<br/>
  **A:** When WPR puts together the .ETL trace file (`WPR -stop MyTraceFile.etl ...`), it finds each referenced native module, loads the module header, and reads the [embedded signature of the debug information](https://github.com/microsoft/MSO-Scripts/wiki/Symbol-Resolution#pdb:~:text=embedded%20signature), thereby generating an "ImageId event" within the trace. Later, if WPA does not find a particular ImageId event within that trace then it cannot resolve those symbols, and it will report simply: _MyModule_!`<Missing ImageId event>`

Even if the trace was collected on a different machine, you can fix it, as long as you have access to the exact same version of that module:
1. Recent versions of [WPA](https://apps.microsoft.com/detail/9n0w1b2bxgnz) provide this table: Graph Explorer > Other > **ImageId Errors**<br/>
   _Alternately, go to the "Images" (modules) table, remove any filters, and enable the "Image Name" and "Image Path" columns._
2. If the module of interest is not in the location specified in the table, copy it to there.<br/>
   _Create the specified path, if needed. If that drive does not exist on this machine, use: [`subst`](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/subst)_
3. Run SymChk (optional, as above) on the module. Make sure that you see in the output:<br/>
   &nbsp;  &nbsp; `[SYMCHK] Searching for symbols to <Module Path> in path <Symbol Server Path>` ...<br/>
   &nbsp;  &nbsp; `[SYMCHK] PDB Matched:  TRUE` ...<br/>
   &nbsp;  &nbsp; `PdbFilename    <Path\Name>.pdb`<br/>
   &nbsp;  &nbsp; `PdbSignature   {<GUID>}`...<br/>
   &nbsp;  &nbsp;&nbsp; etc.<br/>
   _If this doesn't work, either [the native module wasn't built with symbols](Symbol-Resolution#pdb), or the .PDB file is no longer available on the symbol path._
4. Run: `WPR -merge <MyTraceFile>.etl <MyTraceFile>_Fixed.etl -compress`
5. Open the _\_Fixed_.etl file in WPA and verify that the symbols appear in the Stack column for the module of interest:<br/>
   &nbsp; &nbsp;&nbsp; _MSO_Scripts_\\`TraceCPU View -Path <MyTraceFile>_Fixed.etl`<br/>
   _Note that the **ImageId Errors** table is no longer valid after the -merge, so don't go off of that._<br/>
   _Instead you can confirm by running (as below):_<br/>
   &nbsp; &nbsp; `xperf -i <MyTraceFile>_Fixed.etl -a symcache -dbgid | findstr /i <ModuleName>`

<a name="deeper"/>

## Digging Deeper ##
[**XPerf**](https://docs.microsoft.com/en-us/windows-hardware/test/wpt/windows-performance-toolkit-technical-reference) can perform module/symbol operations on an ETL trace.<br/>
(XPerf.exe is often adjacent to WPA.exe, or [available in the ADK / Windows Performance Toolkit](https://aka.ms/adk).)
 * List module names with timestamp & date:<br/>
`xperf -i <TRACE>.etl -a symcache -imageid`
 * List .PDB names with signature (Name + GUID + Age):<br/>
`xperf -i <TRACE>.etl -a symcache -dbgid`
 * Download PDB files and translate to SymCache† all referenced symbols using the [environment variables](Symbol-Resolution#native): _NT_SYMBOL_PATH and _NT_SYMCACHE_PATH<br/>
`xperf -i <TRACE>.etl -symbols -a symcache -build`
 * Download PDB files and translate to SymCache† the symbols of _specific modules_ using the [environment variables](Symbol-Resolution#native):<br/>
`xperf -i <TRACE>.etl -symbols -a symcache -build -image <Module1> <Module2> ...`<br/>
`xperf -i <TRACE>.etl -symbols verbose -a symcache -build -image <Module1> <Module2> ...`  // _with diagnostic output_
 * More info on the trace requirements and environment variables:<br/>
`xperf -help symbols`

 > [!NOTE]
 > If XPerf complains of _lost events_ then add (before -i): `-tle`<br/>
 > If XPerf complains of _time inversions_ then add (before -i): `-tti`

<a name="get-symbols" />

 > [!TIP]
 > **†** Use the **GetSymbols** script to download symbols (.PDB files transcoded to [.SymCache format](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/loading-symbols#symcache-path)) for all or specific modules in a given ETW trace log (.ETL):<br/>
 > Run:&nbsp; _MSO-Scripts_\\`BETA\GetSymbols.bat mypath\mytrace.etl -v`<br/>
 > Run:&nbsp; _MSO-Scripts_\\`BETA\GetSymbols.bat mypath\mytrace.etl Module1.exe Module2.dll ...`<br/>
 > Run:&nbsp; _MSO-Scripts_\\`BETA\GetSymbols.bat /?`

<a name="stackwalk" />

## Missing Stackwalks ##

Symbol resolution is of no value if stackwalk information is missing from WPA's Stack column.

Here are several reasons for finding N/A in the Stack column:
* Stackwalking is not enabled for that ETW provider in the WPR recording profile (.wprp).<br/>
  To see (while tracing) which providers have stackwalking enabled: `Trace<Name> Status -Verbose`<br/>
  To examine a named WPR Profile (eg. `WPRP\CPU.wprp!CPU-Dispatch`): `WPR -ProfileDetails <path>\<Name>.wprp!<ProfileName>`
* Stackwalking among sampled and event-driven ETW providers is intermittently colliding.<br/>
  For example, collecting both CPU samples and FileIO events with stackwalks in the same trace.
* Stackwalks are intermittently timing out. ETW allows only so much time per stackwalk collection (default 400 ms).<br/>
  This is controlled via registry value (REG_DWORD in milliseconds):<br/>
  `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\WMI\Trace!StackCaptureTimeout`
* Stackwalks are getting dropped due to a very high data logging rate.
* Unknowable reasons.
