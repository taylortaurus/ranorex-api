# Touch.Tap Method (Element, Int32, Location, Duration)

> **Summary:** Performs a touch action on the adapter.


| | TouchTap Method (Element, Int32, Location, Duration) |
|---|---|

 
> **Summary:** Performs a touch action on the adapter.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Tap(
	Element element,
	int pointer,
	Location location,
	Duration touchDuration
)Public Shared Sub Tap ( 
	element As Element,
	pointer As Integer,
	location As Location,
	touchDuration As Duration
)
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to perform the Touch action on. pointer Type: System Int32 
 The pointer identifier to use, with zero being the default pointer. location Type: Ranorex Location 
 The location to touch at. touchDuration Type: Ranorex Duration 
 The duration between the down and up phase of the touch. See Also 
#### Reference
 Touch Class Tap Overload Ranorex Namespace