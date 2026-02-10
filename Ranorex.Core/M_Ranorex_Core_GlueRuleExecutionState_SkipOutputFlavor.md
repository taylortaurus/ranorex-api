# GlueRuleExecutionState.SkipOutputFlavor Method

> **Summary:** Instructs the engine to skip all rules with a specific output flavor, if they have not already been executed.


| | GlueRuleExecutionStateSkipOutputFlavor Method |
|---|---|

 
> **Summary:** Instructs the engine to skip all rules with a specific output flavor, if they have not already been executed.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyvoid SkipOutputFlavor(
	string flavorName
)Sub SkipOutputFlavor ( 
	flavorName As String
)
```

 
#### Parameters
 flavorName Type: System String 
 The name of the output flavor whose rules are skipped. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If flavorName is null . |

 See Also 
#### Reference
 GlueRuleExecutionState Interface Ranorex.Core Namespace