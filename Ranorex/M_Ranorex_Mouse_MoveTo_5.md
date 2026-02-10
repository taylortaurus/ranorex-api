# Mouse.MoveTo Method (Point, Duration)

> **Summary:** Moves the mouse to the specified point.


| | MouseMoveTo Method (Point, Duration) |
|---|---|

 
> **Summary:** Moves the mouse to the specified point.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void MoveTo(
	Point point,
	Duration moveTime
)Public Shared Sub MoveTo ( 
	point As Point,
	moveTime As Duration
)
```

 
#### Parameters
 point Type: System.Drawing Point 
 The point in screen coordinates (pixels). moveTime Type: Ranorex Duration 
 The time after which the mouse should be at the specified position. Exceptions 
| Exception | Condition |
|---|---|
| [RanorexException](T_Ranorex_RanorexException.md) | If the specified point is outside of the visible desktop. |

 See Also 
#### Reference
 Mouse Class MoveTo Overload Ranorex Namespace