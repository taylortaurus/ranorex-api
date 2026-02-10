# IElement.GetObjectData Method

> **Summary:** For Ranorex internal use only. Populates a SerializationInfo with the data needed to serialize the target object.


| | IElementGetObjectData Method |
|---|---|

 
> **Summary:** For Ranorex internal use only. Populates a [SerializationInfo](https://docs.microsoft.com/dotnet/api/system.runtime.serialization.serializationinfo) with the data needed to serialize the target object.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyvoid GetObjectData(
	SerializationInfo info,
	StreamingContext context
)Sub GetObjectData ( 
	info As SerializationInfo,
	context As StreamingContext
)
```

 
#### Parameters
 info Type: System.Runtime.Serialization SerializationInfo 
 The SerializationInfo to populate with data. context Type: System.Runtime.Serialization StreamingContext 
 The destination (see StreamingContext ) for this serialization. See Also 
#### Reference
 IElement Interface Ranorex.Core Namespace