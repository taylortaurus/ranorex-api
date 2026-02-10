# Mouse.MoveTo Method (Element, Location, Duration)

> **Summary:** Moves the mouse to the specified location in the element.


| | MouseMoveTo Method (Element, Location, Duration) |
|---|---|

 
> **Summary:** Moves the mouse to the specified location in the element.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void MoveTo(
	Element element,
	Location location,
	Duration moveTime
)Public Shared Sub MoveTo ( 
	element As Element,
	location As Location,
	moveTime As Duration
)
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to move to. location Type: Ranorex Location 
 The location relative to the element to move to. moveTime Type: Ranorex Duration 
 The time after which the mouse should be at the specified position. Exceptions 
| Exception | Condition |
|---|---|
| [RanorexException](T_Ranorex_RanorexException.md) | If the location to move to is outside of the visible desktop. |

 See Also 
#### Reference
 Mouse Class MoveTo Overload Ranorex Namespace