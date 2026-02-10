# Distance.CalculateFixedDistance Method

> **Summary:** Calculates the fixed distance for the specified element rectangle and the given angle.


| | DistanceCalculateFixedDistance Method |
|---|---|

 
> **Summary:** Calculates the fixed distance for the specified element rectangle and the given angle.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic int CalculateFixedDistance(
	Rectangle elementRectangle,
	GestureDirection angle
)Public Function CalculateFixedDistance ( 
	elementRectangle As Rectangle,
	angle As GestureDirection
) As Integer
```

 
#### Parameters
 elementRectangle Type: System.Drawing Rectangle 
 The pixel based rectangle to calculate the fixed distance for. angle Type: Ranorex.Core.Recorder.Touch GestureDirection 
 The angle that determines if width or height will be used for the calculation. 
#### Return Value
 Type: Int32 
 The fixed distance in pixels (rounded). Remarks If the distance is already a fixed distance, simply the fixed distance value will be returned. The given element rectangle and the gesture angle will not affect the distance. These will only affect the distance, if the distance is a proportional distance. The function will determine by the given angle if the width or the height of the element rectangle will be used to calculate the distance. The height will be used if 225 < angle <= 315 or 45 < angle <= 135; otherwise the width will be used. See Also 
#### Reference
 Distance Structure Ranorex.Core Namespace