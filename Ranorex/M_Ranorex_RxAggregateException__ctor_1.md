# RxAggregateException Constructor (IEnumerable(Exception))

> **Summary:** Initializes a new instance of the RxAggregateException class with references to the inner exceptions that are the cause of this exception.


| | RxAggregateException Constructor (IEnumerableException) |
|---|---|

 
> **Summary:** Initializes a new instance of the [RxAggregateException](T_Ranorex_RxAggregateException.md) class with references to the inner exceptions that are the cause of this exception.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic RxAggregateException(
	IEnumerable<Exception> innerExceptions
)Public Sub New ( 
	innerExceptions As IEnumerable(Of Exception)
)
```

 
#### Parameters
 innerExceptions Type: System.Collections.Generic IEnumerable Exception 
 The exceptions that are the cause of the current exception. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | The innerExceptions argument is null. |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | An element of innerExceptions is null. |

 See Also 
#### Reference
 RxAggregateException Class RxAggregateException Overload Ranorex Namespace