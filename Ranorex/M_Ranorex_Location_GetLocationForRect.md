# Location.GetLocationForRect Method

> **Summary:** Gets the coordinates of a given Location corresponding to the specified rectangle.


| | LocationGetLocationForRect Method |
|---|---|

 
> **Summary:** Gets the coordinates of a given [Location](T_Ranorex_Location.md) corresponding to the specified rectangle.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Point GetLocationForRect(
	Rectangle rect
)Public Function GetLocationForRect ( 
	rect As Rectangle
) As Point
```

 
#### Parameters
 rect Type: System.Drawing Rectangle 
 The rectangle. 
#### Return Value
 Type: Point 
 The coordinates resulting from the location and the specified rectangle. Exceptions 
| Exception | Condition |
|---|---|
| [NotSupportedException](https://docs.microsoft.com/dotnet/api/system.notsupportedexception) | If the location is image based. |

 See Also 
#### Reference
 Location Class Ranorex Namespace