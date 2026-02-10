# IAdapter Interface

> **Summary:** The interface for all role and capability adapters.


| | IAdapter Interface |
|---|---|

 
> **Summary:** The interface for all role and capability adapters.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic interface IAdapterPublic Interface IAdapter
```

 
The IAdapter type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [Children](P_Ranorex_Core_IAdapter_Children.md) | Gets the immediate children of this adapter. |
| | [Element](P_Ranorex_Core_IAdapter_Element.md) | The element associated with this adapter. |
| | [Parent](P_Ranorex_Core_IAdapter_Parent.md) | Gets the parent of this adapter. |
| | [ScreenRectangle](P_Ranorex_Core_IAdapter_ScreenRectangle.md) | The bounding rectangle of the element in screen coordinates. |
| | [Visible](P_Ranorex_Core_IAdapter_Visible.md) | True if the element is visible. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [As T ](M_Ranorex_Core_IAdapter_As__1.md) | Returns an adapter of the specified type for the underlying element of the current adapter. |
| | [Filter T ](M_Ranorex_Core_IAdapter_Filter__1.md) | Filters the given element list by the specified adapter type. The returned adapter list correspond to the elements that could be converted to the specified adapter type. |
| | [Find(RxPath)](M_Ranorex_Core_IAdapter_Find.md) | Applies a Ranorex Path to the adapter, returning all elements which match the path. |
| | [Find(RxPath, Duration)](M_Ranorex_Core_IAdapter_Find_1.md) | Applies a Ranorex Path to the adapter, returning instances of a specific adapter type (e.g. Role or Capability). |
| | [Find T (RxPath)](M_Ranorex_Core_IAdapter_Find__1.md) | Applies a Ranorex Path to the adapter, returning instances of a specific adapter type (e.g. Role or Capability). |
| | [Find T (RxPath, Duration)](M_Ranorex_Core_IAdapter_Find__1_1.md) | Applies a Ranorex Path to the adapter, returning instances of a specific adapter type (e.g. Role or Capability). |
| | [FindChild T ](M_Ranorex_Core_IAdapter_FindChild__1.md) | Finds an immediate child element of the given capability adapter type. |
| | [FindChild T (String)](M_Ranorex_Core_IAdapter_FindChild__1_1.md) | **Obsolete. ** Finds an immediate child element of the given capability adapter type with a specific label. |
| | [FindChildren T ](M_Ranorex_Core_IAdapter_FindChildren__1.md) | Finds immediate child elements of the given capability adapter type. |
| | [FindChildren T (String)](M_Ranorex_Core_IAdapter_FindChildren__1_1.md) | **Obsolete. ** Finds immediate child elements of the given capability adapter type with a specific label. |
| | [FindDescendant T ](M_Ranorex_Core_IAdapter_FindDescendant__1.md) | Finds a descendant of the given capability adapter type. |
| | [FindDescendant T (String)](M_Ranorex_Core_IAdapter_FindDescendant__1_1.md) | **Obsolete. ** Finds a descendant of the given capability adapter type with a specific label. |
| | [FindDescendants T ](M_Ranorex_Core_IAdapter_FindDescendants__1.md) | Finds all descendants of the given capability adapter type. |
| | [FindDescendants T (String)](M_Ranorex_Core_IAdapter_FindDescendants__1_1.md) | **Obsolete. ** Finds all descendants of the given capability adapter type with a specific label. |
| | [FindSingle(RxPath)](M_Ranorex_Core_IAdapter_FindSingle.md) | Applies a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Core_IAdapter_Element.md). |
| | [FindSingle(RxPath, Duration)](M_Ranorex_Core_IAdapter_FindSingle_1.md) | Applies a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Core_IAdapter_Element.md). |
| | [FindSingle T (RxPath)](M_Ranorex_Core_IAdapter_FindSingle__1.md) | Applies a Ranorex Path to the adapter, returning a specific adapter type (e.g. Role or Capability). |
| | [FindSingle T (RxPath, Duration)](M_Ranorex_Core_IAdapter_FindSingle__1_1.md) | Applies a Ranorex Path to the adapter, returning a specific adapter type (e.g. Role or Capability). |
| | [TryFindSingle(RxPath, Element )](M_Ranorex_Core_IAdapter_TryFindSingle.md) | Tries to apply a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Core_IAdapter_Element.md). |
| | [TryFindSingle(RxPath, Duration, Element )](M_Ranorex_Core_IAdapter_TryFindSingle_1.md) | Tries to apply a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Core_IAdapter_Element.md). |
| | [TryFindSingle T (RxPath, T )](M_Ranorex_Core_IAdapter_TryFindSingle__1_1.md) | Tries to apply a Ranorex Path to the adapter, returning a specific adapter type (e.g. Role or Capability). |
| | [TryFindSingle T (RxPath, Duration, T )](M_Ranorex_Core_IAdapter_TryFindSingle__1.md) | Tries to apply a Ranorex Path to the adapter, returning a specific adapter type (e.g. Role or Capability). |

 Top See Also 
#### Reference
 Ranorex.Core Namespace