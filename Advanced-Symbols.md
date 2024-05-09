<name a="optimize">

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


<!-- Mention WPA's Symbols window. -->