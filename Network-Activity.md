#### Q: Which apps are talking to the internet? ####
#### Q: Which servers/URLs are they using, and how much data is being transferred? ####
#### Q: Which code is responsible!? ####
#### A: _MSO-Scripts is uniquely able to answer these questions and more!_ ####

### <u>Short Story</u> ###

* MSO-Scripts gathers and correlates key network events from essential network providers: TCP/IP, WinSock, WinINet, WinHTTP, LDAP, URLMon, Chromium, DNS

* It also stitches together symbolic call stacks across various threads to identify the native code which originated each network action.

* A WPA add-in organizes the data into a timeline and activity table.

### <u>Long Story</u> ###

```mermaid
flowchart TD;
   WinSock-->TCP/IP
   WinHTTP-->WinSock
   WinINet-->WinSock
   LDAP-->WinSock
   Chromium-->WinSock
   TCP/IP-.->Network{{Network / Internet}}
   click WinSock "https://www.github.com" "This is a GitHub link!"
```
