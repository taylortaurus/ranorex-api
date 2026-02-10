# GlueRuleExecutionState Interface

> **Summary:** Represents the current state of glue rule execution.


| | GlueRuleExecutionState Interface |
|---|---|

 
> **Summary:** Represents the current state of glue rule execution.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic interface GlueRuleExecutionStatePublic Interface GlueRuleExecutionState
```

 
The GlueRuleExecutionState type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [Action](P_Ranorex_Core_GlueRuleExecutionState_Action.md) | Gets the action which is performed by the element engine while executing the current rule. |
| | [Bucket](P_Ranorex_Core_GlueRuleExecutionState_Bucket.md) | The Bucket contains a readonly list of already constructed elements. |
| | [SourceElement](P_Ranorex_Core_GlueRuleExecutionState_SourceElement.md) | Gets the source element which is used by all applicable glue rules accessing this state. |
| | [SourceFlavorElement](P_Ranorex_Core_GlueRuleExecutionState_SourceFlavorElement.md) | The flavor element the rule is applied to. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [AddElement(FlavorElement)](M_Ranorex_Core_GlueRuleExecutionState_AddElement.md) | Adds a flavor element to the bucket and automatically transforms it into an element. |
| | [AddElement(FlavorElement, Element )](M_Ranorex_Core_GlueRuleExecutionState_AddElement_1.md) | Adds a flavor element to the bucket and automatically transforms it into an element. |
| | [InsertElement(Int32, FlavorElement)](M_Ranorex_Core_GlueRuleExecutionState_InsertElement.md) | Inserts a flavor element at the specified position into the bucket and automatically transforms it into an element. |
| | [InsertElement(Int32, FlavorElement, Element )](M_Ranorex_Core_GlueRuleExecutionState_InsertElement_1.md) | Inserts a flavor element at the specified position into the bucket and automatically transforms it into an element. |
| | [SkipAll](M_Ranorex_Core_GlueRuleExecutionState_SkipAll.md) | Instructs the engine to skip all rules after the current one. |
| | [SkipOutputFlavor](M_Ranorex_Core_GlueRuleExecutionState_SkipOutputFlavor.md) | Instructs the engine to skip all rules with a specific output flavor, if they have not already been executed. |
| | [SkipRule](M_Ranorex_Core_GlueRuleExecutionState_SkipRule.md) | Instructs the engine to skip a rule with a given name, if it has not already been executed. |

 Top See Also 
#### Reference
 Ranorex.Core Namespace