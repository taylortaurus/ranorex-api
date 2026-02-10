# Touch.LongTouch Method (Element, Int32, Location, Duration)

> **Summary:** Performs a long touch action on the adapter with the specified location.


| | TouchLongTouch Method (Element, Int32, Location, Duration) |
|---|---|

 
> **Summary:** Performs a long touch action on the adapter with the specified location.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void LongTouch(
	Element element,
	int pointer,
	Location location,
	Duration longTouchDuration
)Public Shared Sub LongTouch ( 
	element As Element,
	pointer As Integer,
	location As Location,
	longTouchDuration As Duration
)
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to perform the Touch action on. pointer Type: System Int32 
 The pointer identifier to use, with zero being the default pointer. location Type: Ranorex Location 
 The location to touch at. longTouchDuration Type: Ranorex Duration 
 The timespan between the down and up event of the touch. See Also 
#### Reference
 Touch Class LongTouch Overload Ranorex Namespace