# GlueRuleExecutionState.InsertElement Method (Int32, FlavorElement, Element)

> **Summary:** Inserts a flavor element at the specified position into the bucket and automatically transforms it into an element.


| | GlueRuleExecutionStateInsertElement Method (Int32, FlavorElement, Element) |
|---|---|

 
> **Summary:** Inserts a flavor element at the specified position into the bucket and automatically transforms it into an element.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyvoid InsertElement(
	int index,
	FlavorElement flavorElement,
	out Element element
)Sub InsertElement ( 
	index As Integer,
	flavorElement As FlavorElement,
	<OutAttribute> ByRef element As Element
)
```

 
#### Parameters
 index Type: System Int32 
 The index to insert the flavor element at. flavorElement Type: Ranorex.Core FlavorElement 
 The flavor element to insert. element Type: Ranorex.Core Element 
 When the method returns, contains the newly inserted Element or null if Action is Replace . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | If index is less than 0 or greater than the current size of the [Bucket](P_Ranorex_Core_GlueRuleExecutionState_Bucket.md). |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If flavorElement is null and [Action](P_Ranorex_Core_GlueRuleExecutionState_Action.md) is not [Replace](T_Ranorex_Core_LineageGlueRule_Action.md). |

 See Also 
#### Reference
 GlueRuleExecutionState Interface InsertElement Overload Ranorex.Core Namespace