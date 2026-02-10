# FlavorElement.InvokeAction Method

> **Summary:** Needs to be implemented for element action invocation.


| | FlavorElementInvokeAction Method |
|---|---|

 
> **Summary:** Needs to be implemented for element action invocation.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic abstract Object InvokeAction(
	Element element,
	string name,
	Object[] args
)Public MustOverride Function InvokeAction ( 
	element As Element,
	name As String,
	args As Object()
) As Object
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element instance used. name Type: System String 
 The name of the action (lowercased). args Type: System Object 
 A list of invocation parameters. 
#### Return Value
 Type: Object 
 The invocation result. Can be null if the return type is Void . See Also 
#### Reference
 FlavorElement Class Ranorex.Core Namespace