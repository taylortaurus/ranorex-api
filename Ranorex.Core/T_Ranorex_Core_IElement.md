# IElement Interface

> **Summary:** Represents an UI item in the global UI tree. Instances of this class dynamically implement a Role and optional Capabilities, as well as numerous standard properties.


| | IElement Interface |
|---|---|

 
> **Summary:** Represents an UI item in the global UI tree. Instances of this class dynamically implement a Role and optional Capabilities, as well as numerous standard properties.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic interface IElementPublic Interface IElement
```

 
The IElement type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [Actions](P_Ranorex_Core_IElement_Actions.md) | A list of actions the element supports. This list is aggregated from the role and the capabilities. |
| | [Attributes](P_Ranorex_Core_IElement_Attributes.md) | A list of attributes the element supports. This list is aggregated from the role and the capabilities. |
| | [Capabilities](P_Ranorex_Core_IElement_Capabilities.md) | The list of the capabilities the element has. |
| | [ChildIndex](P_Ranorex_Core_IElement_ChildIndex.md) | The index of this element in the parent's child list. Is '-1' if the index is unknown. |
| | [Children](P_Ranorex_Core_IElement_Children.md) | The list of children the element has. |
| | [ClientRectangle](P_Ranorex_Core_IElement_ClientRectangle.md) | The bounding rectangle of the element, relative to the parent. |
| | [DynamicCapability](P_Ranorex_Core_IElement_DynamicCapability.md) | Gets a capability providing dynamic attributes and actions that the element supports. |
| | [Enabled](P_Ranorex_Core_IElement_Enabled.md) | True if the element is enabled. |
| | [FlavorElement](P_Ranorex_Core_IElement_FlavorElement.md) | The flavor element associated with the element. This can be null , for example when using static snapshots. |
| | [FlavorName](P_Ranorex_Core_IElement_FlavorName.md) | The name of the flavor this element belongs to. |
| | [HasFocus](P_Ranorex_Core_IElement_HasFocus.md) | True if the element has the focus. |
| | [IsRemote](P_Ranorex_Core_IElement_IsRemote.md) | Gets a value indicating whether the element resides on a remote device. |
| | [IsSnapshot](P_Ranorex_Core_IElement_IsSnapshot.md) | Gets a value indicating whether this instance is a snapshot. |
| | [Item](P_Ranorex_Core_IElement_Item.md) | Indexer for attribute access. |
| | [Limitations](P_Ranorex_Core_IElement_Limitations.md) | Gets a list of technology specify limitations that are associated with this element. |
| | [Location](P_Ranorex_Core_IElement_Location.md) | The location of the element, relative to its parent. |
| | [Parent](P_Ranorex_Core_IElement_Parent.md) | The parent of the element. |
| | [PreferredCapability](P_Ranorex_Core_IElement_PreferredCapability.md) | The preferred capability of the element. |
| | [Role](P_Ranorex_Core_IElement_Role.md) | The role of the element (= main capability). |
| | [ScreenLocation](P_Ranorex_Core_IElement_ScreenLocation.md) | The location of the element in screen coordinates. |
| | [ScreenRectangle](P_Ranorex_Core_IElement_ScreenRectangle.md) | The bounding rectangle of the element in screen coordinates. |
| | [Size](P_Ranorex_Core_IElement_Size.md) | The (x,y) size of element. |
| | [TopLevelAncestor](P_Ranorex_Core_IElement_TopLevelAncestor.md) | The top-level ancestor of the element. |
| | [Valid](P_Ranorex_Core_IElement_Valid.md) | Returns true if the element is believed to be valid. |
| | [Visible](P_Ranorex_Core_IElement_Visible.md) | True if the element is visible. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [As T ](M_Ranorex_Core_IElement_As__1.md) | Returns an adapter of the specified type for the element. |
| | [CaptureCompressedImage](M_Ranorex_Core_IElement_CaptureCompressedImage.md) | Captures a PNG image of the element. |
| | [EnsureVisible](M_Ranorex_Core_IElement_EnsureVisible.md) | Tries to make the element visible to the user. This is usually accomplished by bringing the element or one of its ancestors to foreground. |
| | [Find(RxPath)](M_Ranorex_Core_IElement_Find.md) | Applies a Ranorex Path to the element. |
| | [Find(RxPath, Duration)](M_Ranorex_Core_IElement_Find_1.md) | Applies a Ranorex Path to the element. |
| | [FindFromPoint(Point)](M_Ranorex_Core_IElement_FindFromPoint.md) | Find an element by screen location. The found element is a descendant of this instance or this instance itself. |
| | [FindFromPoint(Point, RxPath )](M_Ranorex_Core_IElement_FindFromPoint_1.md) | Find an element by screen location and build its RxPath. The found element is a descendant of this instance or this instance itself. |
| | [FindFromUid](M_Ranorex_Core_IElement_FindFromUid.md) | Finds a descendant element by its unique identifier attribute (defined by the owner flavor UidAttribute name). |
| | [FindSingle(RxPath)](M_Ranorex_Core_IElement_FindSingle.md) | Applies a Ranorex Path to the element. |
| | [FindSingle(RxPath, Duration)](M_Ranorex_Core_IElement_FindSingle_1.md) | Applies a Ranorex Path to the element. |
| | [Focus](M_Ranorex_Core_IElement_Focus.md) | Tries to set the focus on the element. |
| | [GetAttributeValue](M_Ranorex_Core_IElement_GetAttributeValue.md) | Returns the value of an attribute. |
| | [GetAttributeValueText(String)](M_Ranorex_Core_IElement_GetAttributeValueText.md) | Returns the value of an attribute converted to its string representation. |
| | [GetAttributeValueText(String, Regex)](M_Ranorex_Core_IElement_GetAttributeValueText_1.md) | Returns the value of an attribute converted to its string representation. If a regex is provided, only the part of the string representation matching the regular expression is returned. |
| | [GetObjectData](M_Ranorex_Core_IElement_GetObjectData.md) | For Ranorex internal use only. Populates a [SerializationInfo](https://docs.microsoft.com/dotnet/api/system.runtime.serialization.serializationinfo) with the data needed to serialize the target object. |
| | [GetPath(PathBuildMode)](M_Ranorex_Core_IElement_GetPath.md) | Builds an absolute RxPath to the element. |
| | [GetPath(PathBuildMode, Element)](M_Ranorex_Core_IElement_GetPath_1.md) | Builds an RxPath to the element, relative to another element. |
| | [GetRobustPath](M_Ranorex_Core_IElement_GetRobustPath.md) | Builds an absolute robust RxPath to the element. |
| | [HasCapability](M_Ranorex_Core_IElement_HasCapability.md) | Tests if the element possesses a certain capability (or role), by name. |
| | [InvokeAction](M_Ranorex_Core_IElement_InvokeAction.md) | Invokes an action on the element. |
| | [InvokeActionWithText](M_Ranorex_Core_IElement_InvokeActionWithText.md) | Invokes an action on the element. |
| | [IsAncestor](M_Ranorex_Core_IElement_IsAncestor.md) | Determines whether the current element is an ancestor of the specified child element. |
| | [IsEqual](M_Ranorex_Core_IElement_IsEqual.md) | Compares two elements by comparing their flavor elements or their screen rectangles if no flavor comparison is possible. |
| | [SetAttributeValue(String, Object)](M_Ranorex_Core_IElement_SetAttributeValue.md) | Sets the value of an attribute. |
| | [SetAttributeValue(String, String)](M_Ranorex_Core_IElement_SetAttributeValue_1.md) | Sets the value of an attribute. |
| | [TryFindSingle(RxPath, Element )](M_Ranorex_Core_IElement_TryFindSingle.md) | Tries to apply a Ranorex Path to the element. |
| | [TryFindSingle(RxPath, Duration, Element )](M_Ranorex_Core_IElement_TryFindSingle_1.md) | Tries to apply a Ranorex Path to the element. |

 Top See Also 
#### Reference
 Ranorex.Core Namespace