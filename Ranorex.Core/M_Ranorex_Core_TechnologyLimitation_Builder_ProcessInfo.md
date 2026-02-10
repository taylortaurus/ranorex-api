# TechnologyLimitation.Builder.ProcessInfo Method

> **Summary:** Sets name and process id of the process causing the limitation warning.


| | TechnologyLimitationBuilderProcessInfo Method |
|---|---|

 
> **Summary:** Sets name and process id of the process causing the limitation warning.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic TechnologyLimitationBuilder ProcessInfo(
	string name,
	Nullable<int> pid
)Public Function ProcessInfo ( 
	name As String,
	pid As Nullable(Of Integer)
) As TechnologyLimitationBuilder
```

 
#### Parameters
 name Type: System String 
 The process name. pid Type: System Nullable Int32 
 The process ID. 
#### Return Value
 Type: TechnologyLimitation Builder 
 A new Builder instance using the new setting. See Also 
#### Reference
 TechnologyLimitation Builder Class Ranorex.Core Namespace