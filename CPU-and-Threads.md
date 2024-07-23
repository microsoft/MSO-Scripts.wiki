## Under Construction ##
Introduction

### <u>The Short Story</u> ###

### <u>Quick Start</u> ###
  * Download and unzip [MSO-Scripts](../archive/refs/heads/main.zip).<br/>
  * _MSO-Scripts_\\`TraceCPU Start [-Lean] [-Lite] [-Hang]`<br/>
  _Exercise the application/scenario._
  * _MSO-Scripts_\\`TraceCPU Stop`
  * _MSO-Scripts_\\`TraceCPU View [-Hang]`

  Options for reduced data collection:<br/>
  `-Lean` : CPU samples only, no stackwalk.<br/>
  `-Lite` : CPU samples only, with stackwalk.<br/>
  `-Hang` : Stackwalk all threads at Start and Stop. (May be slow to Start and to Stop depending on system thread count.)

  List all options:
  * _MSO-Scripts_\\`TraceCPU -?`

### <u>The Long Story</u> ###