# LineageGlueRule.After Property

> **Summary:** A list of rule names which are required to be executed before this rule.


| | LineageGlueRuleAfter Property |
|---|---|

 
> **Summary:** A list of rule names which are required to be executed before this rule.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic IList<string> After { get; }Public ReadOnly Property After As IList(Of String)
	Get
```

 
#### Property Value
 Type: IList String Remarks Only rules registered for the same source flavor will be considered (topological sorting within source flavor). See Also 
#### Reference
 LineageGlueRule Class Ranorex.Core Namespace