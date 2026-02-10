# Location.FixedLocation Property

> **Summary:** Gets the relative pixel location if IsFixed is true. Throws an exception if the location is proportional.


| | LocationFixedLocation Property |
|---|---|

 
> **Summary:** Gets the relative pixel location if [IsFixed](P_Ranorex_Location_IsFixed.md) is true. Throws an exception if the location is proportional.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Point FixedLocation { get; }Public ReadOnly Property FixedLocation As Point
	Get
```

 
#### Property Value
 Type: Point 
 The fixed location. Exceptions 
| Exception | Condition |
|---|---|
| [InvalidOperationException](https://docs.microsoft.com/dotnet/api/system.invalidoperationexception) | If the location is not fixed. |

 See Also 
#### Reference
 Location Class Ranorex Namespace