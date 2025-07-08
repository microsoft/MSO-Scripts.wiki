## MSO-Scripts Goals for Security and Reliability ##

- Present some straightforward ideas for how to use ETW to analyze & track security and reliability issues.
- Expose some of the existing AutoLogger (etc.) sessions, and how to analyze them (not always WPA).
- Show how to create a custom AutoLogger session in filemode with a maximum/circular file, and how to analyze it.
- Show how to track the activity of specific processes _without filling the disk with ETW traces._

## Key ETW Providers ##

- Microsoft-Windows-Security-Auditing &nbsp; [_reference_](https://gist.github.com/andrewkroh/cf48e95aa2f80f33484126e421f888ba)

- Microsoft-Windows-Eventlog

  ...

## Topic ##

- Circular Kernel Context Logger (CKCL)<br/>
  `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Diagnostics\Performance`<br/>
  [ETW Event Tracing for Windows ...](https://www.hecfblog.com/2018/06/etw-event-tracing-for-windows-and-etl.html) _not Microsoft_<br/>
  [What is the Boot CKCL ETL File?](https://www.thewindowsclub.com/what-is-bootckcl-etl-file) _not Microsoft_<br/>
  [Extracting Data with ETW Tracing for Windows](https://www.techtarget.com/searchwindowsserver/tip/Extracting-data-from-memory-dumps-with-Event-Tracing-for-Windows) _not Microsoft_

- [Threat Hunting with ETW Events](https://medium.com/threat-hunters-forge/threat-hunting-with-etw-events-and-helk-part-1-installing-silketw-6eb74815e4a0) _not Microsoft_

- Uncovering Windows Events [Part 1](https://jsecurity101.medium.com/uncovering-window-security-events-ab72e1ec745c) [Part 2](https://jsecurity101.medium.com/uncovering-window-security-events-8c11a9dcdf34) [Part 3](https://jsecurity101.medium.com/uncovering-windows-events-b4b9db7eac54) (_Not MS_)

- [The Windows Security Log Revealed](https://www.ultimatewindowssecurity.com/securitylog/book/default.aspx) (_Not MS_)

## Commentary ##

## Reference (MS) ##

- [New Security Capabilities in ETW](https://techcommunity.microsoft.com/blog/windows-itpro-blog/new-security-capabilities-in-event-tracing-for-windows/3949941)

- Hidden Treasure Intrusion Detection with ETW: [Part 1](https://learn.microsoft.com/en-us/archive/blogs/office365security/hidden-treasure-intrusion-detection-with-etw-part-1) &amp; [Part 2](https://learn.microsoft.com/en-us/archive/blogs/office365security/hidden-treasure-intrusion-detection-with-etw-part-2)

- [Advanced Security Auditing FAQ](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/advanced-security-auditing-faq)

- [Filtering Events using WPR](https://devblogs.microsoft.com/performance-diagnostics/filtering-events-using-wpr/)

- [WPR Profile XML Reference](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/recording-profile-xml-reference)

- [Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent)

# Outline #

- Key ETW Providers for Reliability and Security

- How to Create Your Own Automatic Data Logger (without straining system resources)

- How to Examine the Data (even after a system hang or crash)

- Built-in, Automatic Data Loggers
  - How to determine what data they log
  - How to view the data they log
    - Flush the log
    - Merge the log
    - What data is needed by WPA
    - Alternatives to WPA
