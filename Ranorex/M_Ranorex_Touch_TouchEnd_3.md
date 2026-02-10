# Touch.TouchEnd Method (Element, Int32, Location, Duration)

> **Summary:** Finishes a multi touch operation on the adapter.


| | TouchTouchEnd Method (Element, Int32, Location, Duration) |
|---|---|

 
> **Summary:** Finishes a multi touch operation on the adapter.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void TouchEnd(
	Element element,
	int pointer,
	Location location,
	Duration moveTime
)Public Shared Sub TouchEnd ( 
	element As Element,
	pointer As Integer,
	location As Location,
	moveTime As Duration
)
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to perform the Touch action on. pointer Type: System Int32 
 The pointer identifier to use, with zero being the default pointer. location Type: Ranorex Location 
 The location to touch at. moveTime Type: Ranorex Duration 
 The time it takes the pointer to move to the specified position. See Also 
#### Reference
 Touch Class TouchEnd Overload Ranorex Namespace Touch TouchStart(Element, Int32, Location)