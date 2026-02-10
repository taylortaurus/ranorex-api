# Adapter.SwipeWithoutBoundsCheck Method

> **Summary:** Performs a 'Swipe' operations that starts at the point of the element specified by location, without reporting a warning if the location is outside the element.


| | AdapterSwipeWithoutBoundsCheck Method |
|---|---|

 
> **Summary:** Performs a 'Swipe' operations that starts at the point of the element specified by location, without reporting a warning if the location is outside the element.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void SwipeWithoutBoundsCheck(
	Location startLocation,
	GestureDirection direction,
	Distance distance,
	Duration swipeDuration,
	int steps
)Public Sub SwipeWithoutBoundsCheck ( 
	startLocation As Location,
	direction As GestureDirection,
	distance As Distance,
	swipeDuration As Duration,
	steps As Integer
)
```

 
#### Parameters
 startLocation Type: Ranorex Location 
 The location where the swipe should start. direction Type: Ranorex.Core.Recorder.Touch GestureDirection 
 The direction of the swipe. distance Type: Ranorex.Core Distance 
 The distance to swipe. For custom rotations the values is not pixel exact and will likely get rounded. The rounding is dependent of the technology the swipe is executed on. swipeDuration Type: Ranorex Duration 
 The duration in that the swipe should get performed. steps Type: System Int32 
 How many steps the swipe shall have. A step is one distinct move event on the target technology. The default is '0', this means the target technology determines how many steps are made by applying custom heuristics. A step count of one will produce the event sequence 1x pointer down, 1x pointer move and 1x pointer up. A step count of two will produce the event sequence 1x pointer down, 2x pointer move and 1x pointer up. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | When startLocation is null. |
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | Steps is negative. |
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | Distance is negative. |

 See Also 
#### Reference
 Adapter Class Ranorex Namespace