# TestReport.SetVideoRecordingProviderFactory Method

> **Summary:** Override the default IVideoRecordingProvider to be used with the test report.


| | TestReportSetVideoRecordingProviderFactory Method |
|---|---|

 
> **Summary:** Override the default IVideoRecordingProvider to be used with the test report.
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void SetVideoRecordingProviderFactory(
	Func<IVideoRecordingProvider> factory
)Public Shared Sub SetVideoRecordingProviderFactory ( 
	factory As Func(Of IVideoRecordingProvider)
)
```

 
#### Parameters
 factory Type: System Func IVideoRecordingProvider 
 A function returning a IVideoRecordingProvider on demand. See Also 
#### Reference
 TestReport Class Ranorex.Core.Reporting Namespace