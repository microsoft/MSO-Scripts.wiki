## ETW Tracing Tools ##

- XPerf.exe: _usually adjacent to [WPA](https://apps.microsoft.com/detail/9n0w1b2bxgnz), or it's in the [ADK](https://aka.ms/adk)'s Windows Performance Toolkit._

- [PowerShell](https://learn.microsoft.com/en-us/powershell/module/eventtracingmanagement/) (v5.1+):<br/>


## ETW Trace Log Viewers ##



## ETW Tracing Mechanisms ##



## List Registered ETW Providers ##
- RegEdit:<br/>
&nbsp; &nbsp; `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\WINEVT\Publishers`

## List Running ETW Logging Sessions ##
_Administrator Privilege Required:_
- LogMan:<br/>
&nbsp; &nbsp; `logman -ets query | findstr WPR`
- User Interface:<br/>
&nbsp; &nbsp; Run: PerfMon.msc<br/>
&nbsp; &nbsp; Data Collector Sets > Event Trace Sessions > _dbl-click a session_
- PowerShell (v5.1+):<br/>
&nbsp; &nbsp; `Get-ETWTraceSession -Name *`
- XPerf:<br/>
&nbsp; &nbsp; `xperf -Loggers | findstr -v Flags`<br/>
&nbsp; &nbsp; `xperf -LoggersWithNames`

## Detail a Particular ETW Logging Session ##
- LogMan:<br/>
&nbsp; &nbsp; `logman -ets query "<Session Name>"`<br/>
- PowerShell (v5.1+):<br/>
&nbsp; &nbsp; `Get-ETWTraceSession -Name "<Session Name>"`
- XPerf:<br/>
&nbsp; &nbsp; `xperf -LoggersWithNames "<Session Name>"`

## List AutoLogger Entries ##
- RegEdit:<br/>
&nbsp; &nbsp; `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\WMI\Autologger`
- PowerShell (v5.1+):<br/>
&nbsp; &nbsp; `Get-AutoLoggerConfig`

## Detail a Particular AutoLogger Entry ##
- PowerShell (v5.1+):<br/>
&nbsp; &nbsp; `Get-AutoLoggerConfig "<Session Name>"`
