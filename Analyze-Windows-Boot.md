## Under Construction ##

### **_Why is Windows taking so long to start!?_** ###

The Windows AutoLogger provides a way to track virtually any type of system activity as the OS initializes and signs you in.

## <u>The Short Story</u> ##

The Windows Performance Recorder (WPR)\* provides an easy way to set up a [Windows AutoLogger session](https://learn.microsoft.com/en-us/windows/win32/etw/configuring-and-starting-an-autologger-session) to track system activity during the next OS restart and sign-in.

The MSO-Scripts resources can be used to further facilitate creating and analyzing AutoLogger traces.

\* _WPR.exe is a built-in part of Windows 10/11+, or the [ADK](https://aka.ms/adk)'s Windows Performance Toolkit._

## <u>Quick Start</u> ##

Clone, or download and unzip [MSO-Scripts](../archive/refs/heads/main.zip).<br/>
`cd `_MSO-Scripts_

\# Configure the Windows Autologger to trace CPU & Network activity via ETW at OS Restart.<br/>
`wpr.exe -boottrace -addboot ".\WPRP\CPU.wprp!CPU-SampleOnly" -addboot ".\WPRP\Network.15002.wprp!NetworkMain"`

\# Restart Windows immediately.<br/>
`shutdown -r -t 0`

\# End tracing and capture the ETW Log.<br/>
`wpr.exe -boottrace -stopboot "c:\PerfLogs\MSO-Trace-CPU_Network.etl"`

\# Launch and configure WPA to view the CPU activity.<br/>
`.\TraceCPU View -Path "c:\PerfLogs\MSO-Trace-CPU_Network.etl"`<br/>

\# Launch and configure WPA to view the Network activity.<br/>
`.\BETA\TraceNetwork View -Path "c:\PerfLogs\MSO-Trace-CPU_Network.etl"`

## <U>The Long Story</u> ##

Early in the Windows boot sequence, [the Windows AutoLogger system](https://learn.microsoft.com/en-us/windows/win32/etw/configuring-and-starting-an-autologger-session) enumerates the subkeys the Windows Registry key:<br/>
`HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\WMI\Autologger\...`
For each subkey which contains the value Start=1, the AutoLogger reads its configuration 


- The first switch is: `-boottrace`
- Replace -start with: `-addboot`
- Replace -stop with: &nbsp; `-stopboot`
- Replace -cancel with: `-cancelboot`

