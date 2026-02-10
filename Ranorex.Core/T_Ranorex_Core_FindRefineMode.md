# FindRefineMode Enumeration

> **Summary:** Mode for GetChildLineageFromPoint(Point, FindRefineMode) search postprocessing.


| | FindRefineMode Enumeration |
|---|---|

 
> **Summary:** Mode for [GetChildLineageFromPoint(Point, FindRefineMode )](M_Ranorex_Core_FlavorElement_GetChildLineageFromPoint.md) search postprocessing.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic enum FindRefineModePublic Enumeration FindRefineMode
```

 Members 
| | Member name | Value | Description |
|---|---|---|---|
| | None | 0 | No additional search is needed. |
| | SearchHierarchy | 1 | An additional search is needed and the assumption should be made that the hierarchical relationship of elements in the search is reflected by their geometric structure. |
| | SearchAll | 2 | An additional search is needed and no assumption should be made regarding the relationship of the elements in the search and their geometric structure. |
| | ContinueForeignChildren | 3 | Indicates that the found lineage/element is unusable and that the search should instead be continued on children of the current flavor element that have a foreign flavor. |
| | SearchForElement | 4 | Specifies that the returned lineage [FlavorElement](T_Ranorex_Core_FlavorElement.md) at the specified point should be searched in the flavor subtree by using the [CanReplace(FlavorElement)](M_Ranorex_Core_FlavorElement_CanReplace.md) method. |

 See Also 
#### Reference
 Ranorex.Core Namespace