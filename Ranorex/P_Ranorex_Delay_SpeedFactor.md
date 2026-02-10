# Delay.SpeedFactor Property

> **Summary:** Gets or sets the speed factor. Set to positive infinity or zero to disable delays. Defaults is '1.0'.


| | DelaySpeedFactor Property |
|---|---|

 
> **Summary:** Gets or sets the speed factor. Set to positive infinity or zero to disable delays. Defaults is '1.0'.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static double SpeedFactor { get; set; }Public Shared Property SpeedFactor As Double
	Get
	Set
```

 
#### Property Value
 Type: Double 
 The speed factor. Delays get reduced by that factor, e.g. a speed factor of 2 reduces delays to half their value. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | If the value is negative, NaN, or negative infinity. |

 See Also 
#### Reference
 Delay Class Ranorex Namespace