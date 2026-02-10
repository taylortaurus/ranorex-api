# Adapter.Swipe Method (GestureDirection, Distance)

> **Summary:** Performs a 'Swipe' operation that starts on the center point of the element with a specific direction.


| | AdapterSwipe Method (GestureDirection, Distance) |
|---|---|

 
> **Summary:** Performs a 'Swipe' operation that starts on the center point of the element with a specific direction.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void Swipe(
	GestureDirection direction,
	Distance distance
)Public Sub Swipe ( 
	direction As GestureDirection,
	distance As Distance
)
```

 
#### Parameters
 direction Type: Ranorex.Core.Recorder.Touch GestureDirection 
 The direction of the swipe. distance Type: Ranorex.Core Distance 
 The distance to swipe. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | Distance is negative. |

 See Also 
#### Reference
 Adapter Class Swipe Overload Ranorex Namespace