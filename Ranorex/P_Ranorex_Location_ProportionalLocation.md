# Location.ProportionalLocation Property

> **Summary:** Gets the proportional location if IsFixed is false. Throws an exception if the location is fixed.


| | LocationProportionalLocation Property |
|---|---|

 
> **Summary:** Gets the proportional location if [IsFixed](P_Ranorex_Location_IsFixed.md) is false. Throws an exception if the location is fixed.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic PointF ProportionalLocation { get; }Public ReadOnly Property ProportionalLocation As PointF
	Get
```

 
#### Property Value
 Type: PointF 
 The proportional location. Exceptions 
| Exception | Condition |
|---|---|
| [InvalidOperationException](https://docs.microsoft.com/dotnet/api/system.invalidoperationexception) | If the location is not proportional. |

 See Also 
#### Reference
 Location Class Ranorex Namespace