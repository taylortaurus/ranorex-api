# GestureDirection Implicit Conversion (Double to GestureDirection)

> **Summary:** Implicit conversion operator from double to direction.


| | GestureDirection Conversion (Double to GestureDirection) |
|---|---|

 
> **Summary:** Implicit conversion operator from double to direction.
 Namespace: Ranorex.Core.Recorder.Touch 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static implicit operator GestureDirection (
	double angle
)Public Shared Widening Operator CType ( 
	angle As Double
) As GestureDirection
```

 
#### Parameters
 angle Type: System Double 
 The angle in degrees. Can be any arbitrary double value [double.Min, double.Max] 
#### Return Value
 Type: GestureDirection 
 A gesture direction with the 'Angle' field set to the passed angle value. See Also 
#### Reference
 GestureDirection Structure Overload Ranorex.Core.Recorder.Touch Namespace