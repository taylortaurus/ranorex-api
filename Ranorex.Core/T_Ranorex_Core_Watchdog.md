# Watchdog Class

> **Summary:** Provides a way to abort a thread after a specified timeout.


| | Watchdog Class |
|---|---|

 
> **Summary:** Provides a way to abort a thread after a specified timeout.
 Inheritance Hierarchy System Object 
 Ranorex.Core Watchdog 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class Watchdog : IDisposablePublic Class Watchdog
	Implements IDisposable
```

 
The Watchdog type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [Watchdog(Object, Duration)](M_Ranorex_Core_Watchdog__ctor.md) | Constructs a new instance. |
| | [Watchdog(Object, Duration, Thread)](M_Ranorex_Core_Watchdog__ctor_1.md) | Constructs a new instance. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [WatchedThread](P_Ranorex_Core_Watchdog_WatchedThread.md) | The [Thread](https://docs.microsoft.com/dotnet/api/system.threading.thread) that is watched and aborted if the timeout is elapsed. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [CheckAbortSynchronous](M_Ranorex_Core_Watchdog_CheckAbortSynchronous.md) | Can be called by the watched thread (and the watched thread only) to force the watchdog to check the timeout and consequently abort synchronously. |
| | [Dispose](M_Ranorex_Core_Watchdog_Dispose.md) | Releases all resources held by this instance. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](M_Ranorex_Core_Watchdog_Finalize.md) | When the instance is finalized, frees all resources of the instance. (Overrides [Object Finalize ](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top Remarks When the timeout is reached, the WatchedThread is aborted by calling Abort(Object) on the thread. If you specify a state object in the Watchdog(Object, Duration) constructor, that object is set to the ExceptionState of the ThreadAbortException that is raised when the WatchedThread is aborted due to the timeout being elapsed. 
Note that an asynchronous abort of the watched thread is done not before 150% of the specified timeout are reached. Call the [CheckAbortSynchronous ](M_Ranorex_Core_Watchdog_CheckAbortSynchronous.md) method from the watched thread to abort the watched thread synchronously when the timeout is reached, but before the asynchronous abort happens.
 See Also 
#### Reference
 Ranorex.Core Namespace