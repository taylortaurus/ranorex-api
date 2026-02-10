# TechnologyLimitation.Build Method

> **Summary:** Creates a new builder instance with all mandatory fields.


| | TechnologyLimitationBuild Method |
|---|---|

 
> **Summary:** Creates a new builder instance with all mandatory fields.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static TechnologyLimitationBuilder Build(
	string id,
	string technology,
	string message
)Public Shared Function Build ( 
	id As String,
	technology As String,
	message As String
) As TechnologyLimitationBuilder
```

 
#### Parameters
 id Type: System String 
 A unique identifier for the limitation. technology Type: System String 
 The technology that encountered the limitation. message Type: System String 
 A message that describes the limitation. 
#### Return Value
 Type: TechnologyLimitation Builder 
 Builder. Examples 
```csharp
Copyvar baseBuilder = TechnologyLimitation.Build("sometech-someuniqueid", "sometech", "It did not work.");
var error1 = baseBuilder.ProcessInfo("SomeTechProcess", pid).Create();
var error2 = baseBuilder.HelpUrl("/foo/bar").ProcessInfo("OtherProcess", pid2).Create();
// ...
```

 See Also 
#### Reference
 TechnologyLimitation Class Ranorex.Core Namespace