# PerfTimerContext Class

> **Summary:** A nestable timer context where only the outermost context is timed.


| | PerfTimerContext Class |
|---|---|

 
> **Summary:** A nestable timer context where only the outermost context is timed.
 Inheritance Hierarchy System Object 
 Ranorex.Core.Tracing PerfTimerContext 
 Namespace: Ranorex.Core.Tracing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic sealed class PerfTimerContext : IDisposablePublic NotInheritable Class PerfTimerContext
	Implements IDisposable
```

 
The PerfTimerContext type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [PerfTimerContext](M_Ranorex_Core_Tracing_PerfTimerContext__ctor.md) | Creates a new PerfTimerContext. Intended to be used with 'using'. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [IsActive](P_Ranorex_Core_Tracing_PerfTimerContext_IsActive.md) | Returns if a context is currently active. |
| | [LatestInterval](P_Ranorex_Core_Tracing_PerfTimerContext_LatestInterval.md) | The current interval measured by this context. Use this with PerfTracing.TraceXXX() call to register timing information. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Dispose](M_Ranorex_Core_Tracing_PerfTimerContext_Dispose.md) | Disposes/Closes the current PerfTimerContext. Intended to be used with 'using'. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core.Tracing Namespace