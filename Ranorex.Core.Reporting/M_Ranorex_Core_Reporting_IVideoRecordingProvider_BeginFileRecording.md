# IVideoRecordingProvider.BeginFileRecording Method

> **Summary:** Begin file recording to the specified file name with the specified options.


| | IVideoRecordingProviderBeginFileRecording Method |
|---|---|

 
> **Summary:** Begin file recording to the specified file name with the specified options.
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyvoid BeginFileRecording(
	string fileName,
	VideoRecordingOptions options
)Sub BeginFileRecording ( 
	fileName As String,
	options As VideoRecordingOptions
)
```

 
#### Parameters
 fileName Type: System String 
 The target video file to record to. Uses the extension specified by the provider. options Type: Ranorex.Core.Reporting VideoRecordingOptions 
 The options which should be used for recording, if supported. See Also 
#### Reference
 IVideoRecordingProvider Interface Ranorex.Core.Reporting Namespace