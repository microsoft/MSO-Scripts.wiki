## MSO-Scripts Goals for AI ##

- Create a versatile [WPR Recording Profile](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/recording-profiles): (BETA\WPRP\AI.wprp)
- Create a [regions-of-interest](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/regions-of-interest) file for key ETW Providers: (BETA\WPAP\AI.regions.xlm)
- Create a [WPA View Profile](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/view-profiles) to effectively represent the ETW data: (BETA\WPAP\AI.wpaProfile)
- _Test on a variety of representative systems._
- Create public documentation on [this wiki](https://github.com/microsoft/MSO-Scripts/wiki). 

## Key ETW Providers ##

- ONNXRuntimeTraceLoggingProvider - 929DD115-1ECB-4CB5-B060-EBD4983C421D

- Microsoft.ML.ONNXRuntime - 3a26b1ff-7484-7484-7484-15261f42614d

- Microsoft.Windows.WinML - d766d9ff-112c-4dac-9247-241cf99d123f

- Microsoft.Windows.AI.MachineLearning - BCAD6AEE-C08D-4F66-828C-4C43461A033D

See: [Tracing-Windows](https://onnxruntime.ai/docs/performance/tune-performance/logging_tracing.html#tracing---windows)

Also run: `WPR -ProfileDetails NeuralProcessing`

## Commentary ##

Currently the NPU area is fragmented and far from maturity. [WPA is working](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/whats-new-in-the-windows-performance-toolkit-v11#windows-performance-analyzer) only for devices using [MCDM protocol](https://github.com/MicrosoftDocs/windows-driver-docs/blob/staging/windows-driver-docs-pr/display/mcdm.md). If MCDM is not supported, you should not see anything even collecting traces with the [NeuralProcessing profile](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/whats-new-in-the-windows-performance-toolkit-v11#windows-performance-recorder). MCDM is currently supported on Qualcomm and Intel NPUs.
In most scenarios, AI models are running on top of the [ONNX library](https://onnxruntime.ai/) instead of going directly to NPU drivers. This layer covers the difference between machines with and w/o NPU. ONNX runs computations on regular CPU if NPU is not available. Also, ONNX can use GPUs and some NPUs w/o MCDM support. The ONNX layer has [its own set of ETW providers](https://onnxruntime.ai/docs/performance/tune-performance/logging_tracing.html#tracing---windows).

## Reference ##

[WPR / WPA: Neural Processing Support](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/whats-new-in-the-windows-performance-toolkit-v11)

[How to Measure the Performance of AI Models Running on the Device](https://learn.microsoft.com/en-us/windows/ai/npu-devices/#how-to-measure-performance-of-ai-models-running-locally-on-the-device-npu)

[ONNX Runtime Performance Tuning](https://onnxruntime.ai/docs/performance/tune-performance/)

[Microsoft Compute Driver Model overview](https://github.com/MicrosoftDocs/windows-driver-docs/blob/staging/windows-driver-docs-pr/display/mcdm.md)

[How to Read the NPU Utilization](https://learn.microsoft.com/en-us/answers/questions/1700210/how-to-read-and-output-the-npu-utilization)
