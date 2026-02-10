# GlueRuleExecutionState.SkipRule Method

> **Summary:** Instructs the engine to skip a rule with a given name, if it has not already been executed.


| | GlueRuleExecutionStateSkipRule Method |
|---|---|

 
> **Summary:** Instructs the engine to skip a rule with a given name, if it has not already been executed.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyvoid SkipRule(
	string ruleName
)Sub SkipRule ( 
	ruleName As String
)
```

 
#### Parameters
 ruleName Type: System String 
 The name of the rule to skip. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If ruleName is null . |

 See Also 
#### Reference
 GlueRuleExecutionState Interface Ranorex.Core Namespace