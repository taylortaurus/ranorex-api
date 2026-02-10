# TechnologyLimitation.GetFirstNonIgnoredLimitation Method

> **Summary:** Gets the first non-ignored limitation that applies to element or to one of its ancestors.


| | TechnologyLimitationGetFirstNonIgnoredLimitation Method |
|---|---|

 
> **Summary:** Gets the first non-ignored limitation that applies to element or to one of its ancestors.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static TechnologyLimitation GetFirstNonIgnoredLimitation(
	Element element
)Public Shared Function GetFirstNonIgnoredLimitation ( 
	element As Element
) As TechnologyLimitation
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to get the limitation from. 
#### Return Value
 Type: TechnologyLimitation 
 A non-ignored limitation or null if no limitation applies to the passed element or to one of its parents. See Also 
#### Reference
 TechnologyLimitation Class Ranorex.Core Namespace