# Distance.ProportionalDistance Property

> **Summary:** Gets the proportional distance. Throws an exception if the distance is a fixed distance.


| | DistanceProportionalDistance Property |
|---|---|

 
> **Summary:** Gets the proportional distance. Throws an exception if the distance is a fixed distance.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic double ProportionalDistance { get; }Public ReadOnly Property ProportionalDistance As Double
	Get
```

 
#### Property Value
 Type: Double 
 The proportional distance. Exceptions 
| Exception | Condition |
|---|---|
| [InvalidOperationException](https://docs.microsoft.com/dotnet/api/system.invalidoperationexception) | If the location is not a proportional location. |

 See Also 
#### Reference
 Distance Structure Ranorex.Core Namespace