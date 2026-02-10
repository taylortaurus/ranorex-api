# LineageGlueRule Constructor (String, String, String, String, LineageGlueRule.Action, String[], String[])

> **Summary:** Creates a new rule.


| | LineageGlueRule Constructor (String, String, String, String, LineageGlueRuleAction, String, String) |
|---|---|

 
> **Summary:** Creates a new rule.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyprotected LineageGlueRule(
	string displayName,
	string description,
	string sourceFlavorName,
	string outputFlavorName,
	LineageGlueRuleAction action,
	string[] after,
	string[] before
)Protected Sub New ( 
	displayName As String,
	description As String,
	sourceFlavorName As String,
	outputFlavorName As String,
	action As LineageGlueRuleAction,
	after As String(),
	before As String()
)
```

 
#### Parameters
 displayName Type: System String 
 The name of rule. description Type: System String 
 A short description of the rule. sourceFlavorName Type: System String 
 The name of the flavor this rule applies to. outputFlavorName Type: System String 
 The name of the flavor to which the created elements belong to. action Type: Ranorex.Core LineageGlueRule Action 
 The action this glue rule performs. after Type: System String 
 A list of rule names which are required to be executed before this rule. Only rules registered for the same source flavor can be specified (topological sorting within source flavor). before Type: System String 
 A list of rule names which are required to be executed after this rule. Only rules registered for the same source flavor can be specified (topological sorting within source flavor). See Also 
#### Reference
 LineageGlueRule Class LineageGlueRule Overload Ranorex.Core Namespace