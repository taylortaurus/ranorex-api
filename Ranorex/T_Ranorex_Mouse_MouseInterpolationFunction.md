# Mouse.MouseInterpolationFunction Delegate

> **Summary:** A function for interpolation mouse movements.


| | MouseMouseInterpolationFunction Delegate |
|---|---|

 
> **Summary:** A function for interpolation mouse movements.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic delegate Point MouseInterpolationFunction(
	double lambda,
	Point start,
	Point end
)Public Delegate Function MouseInterpolationFunction ( 
	lambda As Double,
	start As Point,
	end As Point
) As Point
```

 
#### Parameters
 lambda Type: System Double 
 The interpolation parameter in [0,1] (proportional to time) start Type: System.Drawing Point 
 The start point end Type: System.Drawing Point 
 The end point 
#### Return Value
 Type: Point 
 The interpolated point, derived form the inputs. Remarks Note that f(0) must be 'start' and f(1) must be 'end'. See Also 
#### Reference
 Ranorex Namespace