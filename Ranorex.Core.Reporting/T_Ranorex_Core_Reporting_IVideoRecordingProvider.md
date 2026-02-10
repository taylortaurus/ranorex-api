# IVideoRecordingProvider Interface

> **Summary:** Represents a video recording provider for recording tests


| | IVideoRecordingProvider Interface |
|---|---|

 
> **Summary:** Represents a video recording provider for recording tests
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic interface IVideoRecordingProviderPublic Interface IVideoRecordingProvider
```

 
The IVideoRecordingProvider type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [CurrentVideoFileName](P_Ranorex_Core_Reporting_IVideoRecordingProvider_CurrentVideoFileName.md) | The current video file name, if recording is active. |
| | [CurrentVideoLengthSeconds](P_Ranorex_Core_Reporting_IVideoRecordingProvider_CurrentVideoLengthSeconds.md) | The current length, in seconds, of the currently recording video. Zero if no video is recording. |
| | [FileExtension](P_Ranorex_Core_Reporting_IVideoRecordingProvider_FileExtension.md) | The file extension required by this provider for the video file name. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [BeginFileRecording](M_Ranorex_Core_Reporting_IVideoRecordingProvider_BeginFileRecording.md) | Begin file recording to the specified file name with the specified options. |
| | [EndFileRecording](M_Ranorex_Core_Reporting_IVideoRecordingProvider_EndFileRecording.md) | Ends recording for the current video file. |
| | [Initialize](M_Ranorex_Core_Reporting_IVideoRecordingProvider_Initialize.md) | Called once for lazy initial setup. |

 Top See Also 
#### Reference
 Ranorex.Core.Reporting Namespace