# PerfInterval Class

> **Summary:** Represents a performance timing interval.


| | PerfInterval Class |
|---|---|

 
> **Summary:** Represents a performance timing interval.
 Inheritance Hierarchy System Object 
 Ranorex.Core.Tracing PerfInterval 
 Namespace: Ranorex.Core.Tracing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class PerfInterval : IPerfIntervalPublic Class PerfInterval
	Implements IPerfInterval
```

 
The PerfInterval type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [ElapsedMs](P_Ranorex_Core_Tracing_PerfInterval_ElapsedMs.md) | Number of milliseconds elapsed since the interval was started. |
| | [EventStart](P_Ranorex_Core_Tracing_PerfInterval_EventStart.md) | The start timestamp of the interval. |
| | [RelatedActivity](P_Ranorex_Core_Tracing_PerfInterval_RelatedActivity.md) | The Activity related to this interval. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Restart](M_Ranorex_Core_Tracing_PerfInterval_Restart.md) | Restarts the interval timer and rebinds the current activity. |
| | [Resume](M_Ranorex_Core_Tracing_PerfInterval_Resume.md) | Resumes the interval timer, but does not rebind the current activity. |
| | [Start](M_Ranorex_Core_Tracing_PerfInterval_Start.md) | Creates and starts a new interval. |
| | [Stop](M_Ranorex_Core_Tracing_PerfInterval_Stop.md) | Stops the interval timer. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core.Tracing Namespace