# FlavorElement.GetElementCapabilities Method

> **Summary:** Supplies the role, a list of capabilities and a preferred capability names to the caller. This method called when building a new element from the flavor element.


| | FlavorElementGetElementCapabilities Method |
|---|---|

 
> **Summary:** Supplies the role, a list of capabilities and a preferred capability names to the caller. This method called when building a new element from the flavor element.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic abstract void GetElementCapabilities(
	Element parent,
	out Role role,
	out string[] capabilities,
	out string preferredCap
)Public MustOverride Sub GetElementCapabilities ( 
	parent As Element,
	<OutAttribute> ByRef role As Role,
	<OutAttribute> ByRef capabilities As String(),
	<OutAttribute> ByRef preferredCap As String
)
```

 
#### Parameters
 parent Type: Ranorex.Core Element 
 The parent element of the element to be constructed. (for reference only) role Type: Ranorex.Core Role 
 The role the element should have. capabilities Type: System String 
 The list of capabilities the element should have. preferredCap Type: System String 
 The preferred capability the element should have. See Also 
#### Reference
 FlavorElement Class Ranorex.Core Namespace