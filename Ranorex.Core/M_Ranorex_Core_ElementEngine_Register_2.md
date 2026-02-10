# ElementEngine.Register Method (LineageGlueRule)

> **Summary:** Registers a tree construction rule with the element engine.


| | ElementEngineRegister Method (LineageGlueRule) |
|---|---|

 
> **Summary:** Registers a tree construction rule with the element engine.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void Register(
	LineageGlueRule rule
)Public Sub Register ( 
	rule As LineageGlueRule
)
```

 
#### Parameters
 rule Type: Ranorex.Core LineageGlueRule 
 The name of the rule. Exceptions 
| Exception | Condition |
|---|---|
| [RanorexCoreException](T_Ranorex_Core_RanorexCoreException.md) | If registering fails. |

 Remarks Note that the rule names must be unique. This should only be used by the PluginManager . See Also 
#### Reference
 ElementEngine Class Register Overload Ranorex.Core Namespace