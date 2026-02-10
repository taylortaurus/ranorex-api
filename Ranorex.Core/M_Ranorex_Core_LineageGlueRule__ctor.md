# LineageGlueRule Constructor (String, String, String, String, LineageGlueRule.Action)

> **Summary:** Creates a new rule (with no before/after dependencies).


| | LineageGlueRule Constructor (String, String, String, String, LineageGlueRuleAction) |
|---|---|

 
> **Summary:** Creates a new rule (with no before/after dependencies).
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyprotected LineageGlueRule(
	string displayName,
	string description,
	string sourceFlavorName,
	string outputFlavorName,
	LineageGlueRuleAction action
)Protected Sub New ( 
	displayName As String,
	description As String,
	sourceFlavorName As String,
	outputFlavorName As String,
	action As LineageGlueRuleAction
)
```

 
#### Parameters
 displayName Type: System String 
 The name of rule. description Type: System String 
 A short description of the rule. sourceFlavorName Type: System String 
 The name of the flavor this rule applies to. outputFlavorName Type: System String 
 The name of the flavor to which the created elements belong to. action Type: Ranorex.Core LineageGlueRule Action 
 The action performed by the glue rule upon execution. See Also 
#### Reference
 LineageGlueRule Class LineageGlueRule Overload Ranorex.Core Namespace