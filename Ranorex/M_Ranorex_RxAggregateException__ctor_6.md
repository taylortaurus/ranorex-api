# RxAggregateException Constructor (String, Exception)

> **Summary:** Initializes a new instance of the RxAggregateException class with a specified error message and a reference to the inner exception that is the cause of this exception.


| | RxAggregateException Constructor (String, Exception) |
|---|---|

 
> **Summary:** Initializes a new instance of the [RxAggregateException](T_Ranorex_RxAggregateException.md) class with a specified error message and a reference to the inner exception that is the cause of this exception.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic RxAggregateException(
	string message,
	Exception innerException
)Public Sub New ( 
	message As String,
	innerException As Exception
)
```

 
#### Parameters
 message Type: System String 
 The error message that explains the reason for the exception. innerException Type: System Exception 
 The exception that is the cause of the current exception. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | The innerException argument is null. |

 See Also 
#### Reference
 RxAggregateException Class RxAggregateException Overload Ranorex Namespace