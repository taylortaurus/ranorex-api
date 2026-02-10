# Adapter.GetAttributeValue(T) Method

> **Summary:** Gets an attribute value using a generic return type.


| | AdapterGetAttributeValueT Method |
|---|---|

 
> **Summary:** Gets an attribute value using a generic return type.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic T GetAttributeValue<T>(
	string name
)
Public Function GetAttributeValue(Of T) ( 
	name As String
) As T
```

 
#### Parameters
 name Type: System String 
 The name of the attribute. 
#### Type Parameters
 T The type of the attribute. 
#### Return Value
 Type: T 
 The attribute value of the specified type or the default type value if the attribute was not available. See Also 
#### Reference
 Adapter Class Ranorex Namespace