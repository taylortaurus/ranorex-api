# EnsureVisibleBehaviorType Enumeration

> **Summary:** Describes how EnsureVisible calls are forwarded to a FlavorElement.


| | EnsureVisibleBehaviorType Enumeration |
|---|---|

 
> **Summary:** Describes how [EnsureVisible ](M_Ranorex_Core_Element_EnsureVisible.md) calls are forwarded to a FlavorElement.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic enum EnsureVisibleBehaviorTypePublic Enumeration EnsureVisibleBehaviorType
```

 Members 
| | Member name | Value | Description |
|---|---|---|---|
| | Always | 0 | [EnsureVisible ](M_Ranorex_Core_FlavorElement_EnsureVisible.md) is always called if the flavor element is the target or part of the lineage of an [EnsureVisible ](M_Ranorex_Core_Element_EnsureVisible.md) call. |
| | TargetOnly | 1 | [EnsureVisible ](M_Ranorex_Core_FlavorElement_EnsureVisible.md) is only called if the flavor element is the target of an [EnsureVisible ](M_Ranorex_Core_Element_EnsureVisible.md) call. |
| | Never | 2 | [EnsureVisible ](M_Ranorex_Core_FlavorElement_EnsureVisible.md) is never called on the flavor element. |

 See Also 
#### Reference
 Ranorex.Core Namespace