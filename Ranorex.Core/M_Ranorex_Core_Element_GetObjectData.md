# Element.GetObjectData Method

> **Summary:** For Ranorex internal use only. Populates a SerializationInfo with the data needed to serialize the target object.


| | ElementGetObjectData Method |
|---|---|

 
> **Summary:** For Ranorex internal use only. Populates a [SerializationInfo](https://docs.microsoft.com/dotnet/api/system.runtime.serialization.serializationinfo) with the data needed to serialize the target object.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual void GetObjectData(
	SerializationInfo info,
	StreamingContext context
)Public Overridable Sub GetObjectData ( 
	info As SerializationInfo,
	context As StreamingContext
)
```

 
#### Parameters
 info Type: System.Runtime.Serialization SerializationInfo 
 The SerializationInfo to populate with data. context Type: System.Runtime.Serialization StreamingContext 
 The destination (see StreamingContext ) for this serialization. 
#### Implements
 IElement GetObjectData(SerializationInfo, StreamingContext) 
 ISerializable GetObjectData(SerializationInfo, StreamingContext) 
 See Also 
#### Reference
 Element Class Ranorex.Core Namespace