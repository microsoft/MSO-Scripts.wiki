## Under Construction ##

### <u>The Short Story</u> ###



### <u>Quick Start</u> ###

`wpr.exe -boottrace -addboot ".\WPRP\CPU.wprp!CPU-SampleOnly" -addboot ".\WPRP\Network.15002.wprp!NetworkFull"`

`shutdown -r -t 0`

`wpr.exe -boottrace -stopboot "c:\PerfLogs\MSO-Trace-CPU_Network.etl"`

`.\TraceCPU View -Path "c:\PerfLogs\MSO-Trace-CPU_Network.etl"`<br/>
`.\BETA\TraceNetwork View -Path "c:\PerfLogs\MSO-Trace-CPU_Network.etl"`


### <U>The Long Story</u> ###

Early in the Windows boot sequence, [the Windows AutoLogger system](https://learn.microsoft.com/en-us/windows/win32/etw/configuring-and-starting-an-autologger-session) enumerates the subkeys the Windows Registry key:<br/>
`HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\WMI\Autologger\...`
For each subkey which contains the value Start=1, the AutoLogger reads its configuration 

