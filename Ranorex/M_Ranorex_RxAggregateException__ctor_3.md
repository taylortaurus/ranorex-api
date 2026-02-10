# RxAggregateException Constructor (SerializationInfo, StreamingContext)

> **Summary:** Initializes a new instance of the RxAggregateException class with serialized data.


| | RxAggregateException Constructor (SerializationInfo, StreamingContext) |
|---|---|

 
> **Summary:** Initializes a new instance of the [RxAggregateException](T_Ranorex_RxAggregateException.md) class with serialized data.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyprotected RxAggregateException(
	SerializationInfo info,
	StreamingContext context
)Protected Sub New ( 
	info As SerializationInfo,
	context As StreamingContext
)
```

 
#### Parameters
 info Type: System.Runtime.Serialization SerializationInfo 
 The SerializationInfo that holds the serialized object data about the exception being thrown. context Type: System.Runtime.Serialization StreamingContext 
 The StreamingContext that contains contextual information about the source or destination. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | The info argument is null. |
| [SerializationException](https://docs.microsoft.com/dotnet/api/system.runtime.serialization.serializationexception) | The exception could not be deserialized correctly. |

 See Also 
#### Reference
 RxAggregateException Class RxAggregateException Overload Ranorex Namespace