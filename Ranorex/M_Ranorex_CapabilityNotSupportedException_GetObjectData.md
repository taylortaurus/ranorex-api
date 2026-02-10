# CapabilityNotSupportedException.GetObjectData Method

> **Summary:** When overridden in a derived class, sets the SerializationInfo with information about the exception.


| | CapabilityNotSupportedExceptionGetObjectData Method |
|---|---|

 
> **Summary:** When overridden in a derived class, sets the [SerializationInfo](https://docs.microsoft.com/dotnet/api/system.runtime.serialization.serializationinfo) with information about the exception.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic override void GetObjectData(
	SerializationInfo info,
	StreamingContext context
)Public Overrides Sub GetObjectData ( 
	info As SerializationInfo,
	context As StreamingContext
)
```

 
#### Parameters
 info Type: System.Runtime.Serialization SerializationInfo 
 The SerializationInfo that holds the serialized object data about the exception being thrown. context Type: System.Runtime.Serialization StreamingContext 
 The StreamingContext that contains contextual information about the source or destination. 
#### Implements
 ISerializable GetObjectData(SerializationInfo, StreamingContext) 
 _Exception GetObjectData(SerializationInfo, StreamingContext) 
 Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | The info parameter is a null reference (Nothing in Visual Basic). |

 See Also 
#### Reference
 CapabilityNotSupportedException Class Ranorex Namespace