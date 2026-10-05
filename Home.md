# Welcome to MSO-Scripts! #

## Democratizing Windows Performance Analysis ##

### _Why is that app so slow!?_ ###
### _What is the system even doing!?_ ###
### _What code / component is responsible!?_ ###

### Easily analyze the _behavior_ and _resource usage_ of Microsoft Office, Windows, and related apps: ###
* CPU
* Network Connections and Activity
* Memory: RAM, Heap, Virtual Memory
* File & Disk I/O
* Handles: Kernel, User, GDI
* Registry
* Thread Activity
* _Anything and everything else!_

### What types of code does it work with? ###
* Native Code: C++ / C / Assembly
* Managed Code: C# / Common Language Runtime
* JavaScript: Chromium / Chakra

### How does it do it? ###
* Uses Event Tracing for Windows [(ETW)](https://learn.microsoft.com/en-us/windows/win32/etw/event-tracing-portal) and Microsoft's Windows Performance Analyzer [(WPA)](https://apps.microsoft.com/detail/9n0w1b2bxgnz)
* Pre-configured to expose usage of common resources over time.
* Reveals the names of the modules and functions responsible ([symbolic call stacks](https://www.techopedia.com/definition/25586/call-stack-c)).
* Handles all the tricky cases with a few simple commands.
* Highly Customizable: 1000s of resource types are traceable.
* Straightforward Documentation gets you up-to-speed.

> [![MSO-Scripts: Introduction](https://i.ytimg.com/vi/7Ko0qaG18bI/mqdefault.jpg)](https://www.youtube.com/watch?v=7Ko0qaG18bI&list=PLK7x5non_QDrnObIXO2l7r-mhoxmQeRXx&index=1)<br/>
> &nbsp; &nbsp; &nbsp; **MSO-Scripts: Introduction** (_Video Link_)

<br/>

### What are the requirements? ###
#### Capture the Trace ####
* Windows 11+, 10, 8.x, 7: &nbsp; x86 / x64 / ARM
* PowerShell 2+, [Core and Desktop](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_powershell_editions?#long-description) (_part of Windows_)
* Windows Performance Recorder [(WPR)](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/windows-performance-recorder) (_part of Windows 10+, or the [Windows ADK](https://aka.ms/ADK)_)
* Adminstrator access

#### Analyze the Trace ####
* Windows 11+, 10, 8.1: &nbsp; x64 / ARM64
* PowerShell 2+, Core and Desktop (_part of Windows_)
* Windows Performance Analyzer [(WPA)](https://apps.microsoft.com/detail/9n0w1b2bxgnz)

### _How do I get started!?_ ###

See: [FAQ - Quick Start](Frequently-Asked-Questions#QuickStart)

<br/>

## Programmers' Creed ##
I will claim credit for the functionality provided by my code.<br/>
I will accept responsibility for the resources it consumes.