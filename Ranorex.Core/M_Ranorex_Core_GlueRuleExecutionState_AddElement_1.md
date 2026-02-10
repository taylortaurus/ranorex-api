# GlueRuleExecutionState.AddElement Method (FlavorElement, Element)

> **Summary:** Adds a flavor element to the bucket and automatically transforms it into an element.


| | GlueRuleExecutionStateAddElement Method (FlavorElement, Element) |
|---|---|

 
> **Summary:** Adds a flavor element to the bucket and automatically transforms it into an element.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyvoid AddElement(
	FlavorElement flavorElement,
	out Element element
)Sub AddElement ( 
	flavorElement As FlavorElement,
	<OutAttribute> ByRef element As Element
)
```

 
#### Parameters
 flavorElement Type: Ranorex.Core FlavorElement 
 The flavor element to add. element Type: Ranorex.Core Element 
 When the method returns, contains the newly added Element or null if Action is Replace . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If flavorElement is null and [Action](P_Ranorex_Core_GlueRuleExecutionState_Action.md) is not [Replace](T_Ranorex_Core_LineageGlueRule_Action.md). |

 Remarks If Action is Replace , pass null to remove the SourceElement from the element tree. See Also 
#### Reference
 GlueRuleExecutionState Interface AddElement Overload Ranorex.Core Namespace