# Distance.FixedDistance Property

> **Summary:** Gets the fixed distance in pixels. Throws an exception if the distance is a proportional distance.


| | DistanceFixedDistance Property |
|---|---|

 
> **Summary:** Gets the fixed distance in pixels. Throws an exception if the distance is a proportional distance.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic int FixedDistance { get; }Public ReadOnly Property FixedDistance As Integer
	Get
```

 
#### Property Value
 Type: Int32 
 The fixed distance. Exceptions 
| Exception | Condition |
|---|---|
| [InvalidOperationException](https://docs.microsoft.com/dotnet/api/system.invalidoperationexception) | If the location is not a fixed location. |

 See Also 
#### Reference
 Distance Structure Ranorex.Core Namespace