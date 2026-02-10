# IHost Interface

> **Summary:** Represents a machine/device that provides UI elements that can be automated by Ranorex.


| | IHost Interface |
|---|---|

 
> **Summary:** Represents a machine/device that provides UI elements that can be automated by Ranorex.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic interface IHost : IAdapterPublic Interface IHost
	Inherits IAdapter
```

 
The IHost type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [Children](P_Ranorex_Core_IAdapter_Children.md) | Gets the immediate children of this adapter. (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [Element](P_Ranorex_Core_IAdapter_Element.md) | The element associated with this adapter. (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [Parent](P_Ranorex_Core_IAdapter_Parent.md) | Gets the parent of this adapter. (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [ScreenRectangle](P_Ranorex_Core_IAdapter_ScreenRectangle.md) | The bounding rectangle of the element in screen coordinates. (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [Visible](P_Ranorex_Core_IAdapter_Visible.md) | True if the element is visible. (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [As T ](M_Ranorex_Core_IAdapter_As__1.md) | Returns an adapter of the specified type for the underlying element of the current adapter. (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [CloseApplication(Int32)](M_Ranorex_Core_IHost_CloseApplication_1.md) | Closes an application with the specified process ID by trying to close its main window. |
| | [CloseApplication(Int32, Duration)](M_Ranorex_Core_IHost_CloseApplication_2.md) | Closes an application with the specified process ID by trying to close its main window. |
| | [CloseApplication(Element, Duration)](M_Ranorex_Core_IHost_CloseApplication.md) | Closes an application or web page which contains the specified element. If the application does not react to the close request within the specified grace period, the application process is killed. |
| | [Filter T ](M_Ranorex_Core_IAdapter_Filter__1.md) | Filters the given element list by the specified adapter type. The returned adapter list correspond to the elements that could be converted to the specified adapter type. (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [Find(RxPath)](M_Ranorex_Core_IAdapter_Find.md) | Applies a Ranorex Path to the adapter, returning all elements which match the path. (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [Find(RxPath, Duration)](M_Ranorex_Core_IAdapter_Find_1.md) | Applies a Ranorex Path to the adapter, returning instances of a specific adapter type (e.g. Role or Capability). (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [FindChild T ](M_Ranorex_Core_IAdapter_FindChild__1.md) | Finds an immediate child element of the given capability adapter type. (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [FindChild T (String)](M_Ranorex_Core_IAdapter_FindChild__1_1.md) | **Obsolete. ** Finds an immediate child element of the given capability adapter type with a specific label. (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [FindChildren T ](M_Ranorex_Core_IAdapter_FindChildren__1.md) | Finds immediate child elements of the given capability adapter type. (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [FindChildren T (String)](M_Ranorex_Core_IAdapter_FindChildren__1_1.md) | **Obsolete. ** Finds immediate child elements of the given capability adapter type with a specific label. (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [FindDescendant T ](M_Ranorex_Core_IAdapter_FindDescendant__1.md) | Finds a descendant of the given capability adapter type. (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [FindDescendant T (String)](M_Ranorex_Core_IAdapter_FindDescendant__1_1.md) | **Obsolete. ** Finds a descendant of the given capability adapter type with a specific label. (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [FindDescendants T ](M_Ranorex_Core_IAdapter_FindDescendants__1.md) | Finds all descendants of the given capability adapter type. (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [FindDescendants T (String)](M_Ranorex_Core_IAdapter_FindDescendants__1_1.md) | **Obsolete. ** Finds all descendants of the given capability adapter type with a specific label. (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [FindSingle(RxPath)](M_Ranorex_Core_IAdapter_FindSingle.md) | Applies a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Core_IAdapter_Element.md). (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [FindSingle(RxPath, Duration)](M_Ranorex_Core_IAdapter_FindSingle_1.md) | Applies a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Core_IAdapter_Element.md). (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [KillApplication](M_Ranorex_Core_IHost_KillApplication.md) | Kills the process which contains the specified element. |
| | [OpenBrowser(String, String)](M_Ranorex_Core_IHost_OpenBrowser.md) | Opens a web page in the specified browser. |
| | [OpenBrowser(String, String, String, Boolean, Boolean, Boolean, Boolean, Boolean)](M_Ranorex_Core_IHost_OpenBrowser_1.md) | **Obsolete. ** Opens a web page in the specified browser. |
| | [OpenBrowser(String, String, String, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean)](M_Ranorex_Core_IHost_OpenBrowser_2.md) | Opens a web page in the specified browser. |
| | [OpenBrowser(String, String, String, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean)](M_Ranorex_Core_IHost_OpenBrowser_3.md) | **Obsolete. ** Opens a web page in the specified browser. |
| | [OpenBrowser(String, String, String, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean)](M_Ranorex_Core_IHost_OpenBrowser_4.md) | Opens a web page in the specified browser. |
| | [TryFindSingle(RxPath, Element )](M_Ranorex_Core_IAdapter_TryFindSingle.md) | Tries to apply a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Core_IAdapter_Element.md). (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [TryFindSingle(RxPath, Duration, Element )](M_Ranorex_Core_IAdapter_TryFindSingle_1.md) | Tries to apply a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Core_IAdapter_Element.md). (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [TryFindSingle T (RxPath, T )](M_Ranorex_Core_IAdapter_TryFindSingle__1_1.md) | Tries to apply a Ranorex Path to the adapter, returning a specific adapter type (e.g. Role or Capability). (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |
| | [TryFindSingle T (RxPath, Duration, T )](M_Ranorex_Core_IAdapter_TryFindSingle__1.md) | Tries to apply a Ranorex Path to the adapter, returning a specific adapter type (e.g. Role or Capability). (Inherited from [IAdapter](T_Ranorex_Core_IAdapter.md).) |

 Top Extension Methods 
| | Name | Description |
|---|---|---|
| | [TryGetAsWebDriverEndpoint](M_Ranorex_Core_HostExtensions_TryGetAsWebDriverEndpoint.md) | Tries to convert the current host to a WebDriver endpoint. (Defined by [HostExtensions](T_Ranorex_Core_HostExtensions.md).) |

 Top See Also 
#### Reference
 Ranorex.Core Namespace