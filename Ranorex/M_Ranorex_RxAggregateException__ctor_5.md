# RxAggregateException Constructor (String, IEnumerable(Exception))

> **Summary:** Initializes a new instance of the RxAggregateException class with a specified error message and references to the inner exceptions that are the cause of this exception.


| | RxAggregateException Constructor (String, IEnumerableException) |
|---|---|

 
> **Summary:** Initializes a new instance of the [RxAggregateException](T_Ranorex_RxAggregateException.md) class with a specified error message and references to the inner exceptions that are the cause of this exception.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic RxAggregateException(
	string message,
	IEnumerable<Exception> innerExceptions
)Public Sub New ( 
	message As String,
	innerExceptions As IEnumerable(Of Exception)
)
```

 
#### Parameters
 message Type: System String 
 The error message that explains the reason for the exception. innerExceptions Type: System.Collections.Generic IEnumerable Exception 
 The exceptions that are the cause of the current exception. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | The innerExceptions argument is null. |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | An element of innerExceptions is null. |

 See Also 
#### Reference
 RxAggregateException Class RxAggregateException Overload Ranorex Namespace