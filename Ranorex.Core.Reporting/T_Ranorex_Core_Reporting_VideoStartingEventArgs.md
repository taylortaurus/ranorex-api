# VideoStartingEventArgs Class

> **Summary:** Event arguments for the VideoStarting event. Allows override if recording should be started and setting a custom file name.


| | VideoStartingEventArgs Class |
|---|---|

 
> **Summary:** Event arguments for the VideoStarting event. Allows override if recording should be started and setting a custom file name.
 Inheritance Hierarchy System Object 
 System EventArgs 
 Ranorex.Core.Reporting VideoStartingEventArgs 
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class VideoStartingEventArgs : EventArgsPublic Class VideoStartingEventArgs
	Inherits EventArgs
```

 
The VideoStartingEventArgs type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [VideoStartingEventArgs](M_Ranorex_Core_Reporting_VideoStartingEventArgs__ctor.md) | Initializes a new instance of the VideoStartingEventArgs class |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [RelatedActivity](P_Ranorex_Core_Reporting_VideoStartingEventArgs_RelatedActivity.md) | The activity in the current TestReport related to this video (e.g. a TestCaseActivity) |
| | [StartVideo](P_Ranorex_Core_Reporting_VideoStartingEventArgs_StartVideo.md) | Determines whether the video recording should actually start. |
| | [VideoFileName](P_Ranorex_Core_Reporting_VideoStartingEventArgs_VideoFileName.md) | The file name for the newly recorded video. A relative path is based on the report location. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core.Reporting Namespace