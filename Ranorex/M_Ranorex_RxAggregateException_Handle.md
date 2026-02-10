# RxAggregateException.Handle Method

> **Summary:** Invokes a handler on each Exception contained by this RxAggregateException.


| | RxAggregateExceptionHandle Method |
|---|---|

 
> **Summary:** Invokes a handler on each [Exception](https://docs.microsoft.com/dotnet/api/system.exception) contained by this [RxAggregateException](T_Ranorex_RxAggregateException.md).
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void Handle(
	Func<Exception, bool> predicate
)Public Sub Handle ( 
	predicate As Func(Of Exception, Boolean)
)
```

 
#### Parameters
 predicate Type: System Func Exception , Boolean 
 The predicate to execute for each exception. The predicate accepts as an argument the Exception to be processed and returns a Boolean to indicate whether the exception was handled. Exceptions 
| Exception | Condition |
|---|---|
| [RxAggregateException](T_Ranorex_RxAggregateException.md) | An exception contained by this [RxAggregateException](T_Ranorex_RxAggregateException.md) was not handled. |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | The predicate argument is null. |

 Remarks Each invocation of the predicate returns true or false to indicate whether the Exception was handled. After all invocations, if any exceptions went unhandled, all unhandled exceptions will be put into a new RxAggregateException which will be thrown. Otherwise, the Handle(Func Exception, Boolean ) method simply returns. If any invocations of the predicate throws an exception, it will halt the processing of any more exceptions and immediately propagate the thrown exception as-is. See Also 
#### Reference
 RxAggregateException Class Ranorex Namespace