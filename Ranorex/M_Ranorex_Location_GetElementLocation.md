# Location.GetElementLocation Method

> **Summary:** Gets the coordinates of a given Location corresponding to the specified element.


| | LocationGetElementLocation Method |
|---|---|

 
> **Summary:** Gets the coordinates of a given [Location](T_Ranorex_Location.md) corresponding to the specified element.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Point GetElementLocation(
	Element element,
	bool relative
)Public Function GetElementLocation ( 
	element As Element,
	relative As Boolean
) As Point
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element. relative Type: System Boolean 
 A value specifying if the returned coordinates are relative to the element location or absolute (=screen) coordinates. 
#### Return Value
 Type: Point 
 The coordinates resulting from the location and the specified element. See Also 
#### Reference
 Location Class Ranorex Namespace