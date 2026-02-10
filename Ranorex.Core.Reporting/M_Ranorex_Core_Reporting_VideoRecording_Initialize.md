# VideoRecording.Initialize Method

> **Summary:** Initializes and configures video recording functionality when using the test suite (or the activity stack directly).


| | VideoRecordingInitialize Method |
|---|---|

 
> **Summary:** Initializes and configures video recording functionality when using the test suite (or the activity stack directly).
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void Initialize(
	string reportSubFolder = "videos",
	IVideoRecordingProvider recordingProvider = null
)Public Sub Initialize ( 
	Optional reportSubFolder As String = "videos",
	Optional recordingProvider As IVideoRecordingProvider = Nothing
)
```

 
#### Parameters
 reportSubFolder (Optional) Type: System String 
 The sub folder name of the report folder where video files are placed. recordingProvider (Optional) Type: Ranorex.Core.Reporting IVideoRecordingProvider 
 An optional instance of the video recording provider used for capturing/compression. See Also 
#### Reference
 VideoRecording Class Ranorex.Core.Reporting Namespace