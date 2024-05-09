<a name="optimize"/>

## Speed Up Native Symbol Resolution ##

When a WPA table has enabled a _Stack_ column, most symbols may need to resolve before analysis can proceed.

**Q:** Why might it take a long time for WPA to resolve symbols?<br/>
_What's it doing!?_

**A:** WPA is doing the following:
1. Searching for hundreds of PDB symbol files (which may _still_ not exist)
2. Downloading large PDB files
3. Translating PDB files to SymCache format
4. Finding / loading each SymCache file

**Solutions:**
* Close as many apps as possible before capturing a trace.<br/>
_With less code active on the system, there will be fewer modules referenced once the trace is captured._
* Be patient! The second round is always faster, since most symbol files will have been cached.
* Launch WPA (_View command_) with the -FastSym switch. _This eliminates the slowdown from steps 1-3 above._<br>
 &nbsp; &nbsp; `TraceCPU View -FastSym`<br/>
This works by launching WPA with: _-symcacheonly_
* Limit WPA to load symbols for just a few processes.<br/>
&nbsp; &nbsp; In WPA: Trace > Configure Symbol Paths > Load Settings tab > Enable: Load symbols per the following restrictions:<br/>
&nbsp; &nbsp; &nbsp; &nbsp; "Load symbols for the following processes:"<br/>
&nbsp; &nbsp; &nbsp; &nbsp; _Add the binary names of the processes of interest: Outlook.exe, Excel.exe, etc._
* Windows Defender has been observed to scan and slow symbol downloads. You can control this using the SymbolScan script:<br/>
&nbsp; &nbsp; - To exclude WPA symbol/trace files from Defender scans, run: `SymbolScan -Prevent`<br/>
&nbsp; &nbsp; - To restore Defender to scanning WPA symbol/trace files, run: `SymbolScan -Allow`<br/>
&nbsp; &nbsp; - To list WPA symbol/trace files excluded from Defender scans, run: `SymbolScan`<br/>

<a name="share"/>

## Share Symbols with Others ##
It may not be enough to share a .ETL trace file with colleagues if they don't have access to the same symbol files, such as when some of the referenced modules were built locally.

**<u>Solution 1</u>:** Embed the symbols within the trace file.
* Within WPA: Open the trace and load symbols. Make sure all symbols of interest are loaded, but exclude (for efficiency) symbols which may extraneous:
Trace > Configure Symbol Paths > Load Settings
* In WPA, select: File > Export Package<br/>
This creates [a .WPAPK file](https://docs.microsoft.com/en-us/windows-hardware/test/wpt/packaging-and-sharing-wpa-packages), which is a zipped archive of the .ETL trace, the .SymCache symbol files, and the .wpaProfile view configuration.<br/>
You load a .WPAPK file into WPA much like you would an ordinary .ETL file.
* NOTE: Those embedded symbols, once loaded into WPA, will also be available to other traces on the same machine thereafter.

**<u>Solution 2</u>:** Cache generated SymCache files to a common server share.
* Set up a commonly accessible UNC server share: \\\\centralserver\symcache
* Set that UNC share path as the shared cache store for SymCache files:<br/>
 &nbsp; &nbsp; - `set _NT_SYMCACHE_PATH = \\centralserver\symcache*<any_additional_paths>`<br/>
 &nbsp; &nbsp; - Within WPA: Trace > Configure Symbol Paths > SymCache > SymCache Generation Folder = \\\\centralserver\symcache

<a name="troubleshoot"/>

## Troubleshoot Symbol Resolution ##

<!-- Mention WPA's Symbols window. -->

<a name="deeper"/>

## Digging Deeper ##
On rare occasion you need more visibility into a trace's symbol information, perhaps to resolve symbol errors or generate a disassembly.

* WPA's 'Images' (Modules) table lists each module per process with detailed information.
* WPA's 'Symbols Hub' table (Windows menu) lists symbols found within the trace, filterable by status.
* [XPerf.exe](https://docs.microsoft.com/en-us/windows-hardware/test/wpt/windows-performance-toolkit-technical-reference) can perform module/symbol operations on an ETL trace. (XPerf.exe is often adjacent to WPA.exe, or [available in the ADK / Windows Performance Toolkit](https://aka.ms/adk).)
  * List module names with timestamp & date:<br/>
`xperf -i <TRACE>.etl -a symcache -imageid`
  * List .PDB names with signature (Name + GUID + Age):<br/>
`xperf -i <TRACE>.etl -a symcache -dbgid`
  * (Re)download PDB files and translate to SymCache all referenced symbols using the [environment variables](Symbol-Resolution#native): _NT_SYMBOL_PATH and _NT_SYMCACHE_PATH<br/>
`xperf -i <TRACE>.etl -symbols -a symcache -build`
  * More info on the trace requirements and environment variables:<br/>
`xperf -help symbols`
 > [!NOTE]
 > If XPerf complains of _lost events_ then add (before -i): `-tle`<br/>
 > If XPerf complains of _time inversions_ then add (before -i): `-tti`
