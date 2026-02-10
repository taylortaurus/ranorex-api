# Adapter.TryCreate(T) Method (Element, T)

> **Summary:** Tries to construct an adapter of a specific type for a given element.


| | AdapterTryCreateT Method (Element, T) |
|---|---|

 
> **Summary:** Tries to construct an adapter of a specific type for a given element.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool TryCreate<T>(
	Element element,
	out T adapter
)
where T : Adapter
Public Shared Function TryCreate(Of T As Adapter) ( 
	element As Element,
	<OutAttribute> ByRef adapter As T
) As Boolean
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element associated with the adapter. adapter Type: T 
 When this method returns, the created adapter instance, if it could be created; otherwise a null reference. 
#### Type Parameters
 T The type of adapter to construct. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: Boolean 
 true if an adapter was successfully created, otherwise false . See Also 
#### Reference
 Adapter Class TryCreate Overload Ranorex Namespace