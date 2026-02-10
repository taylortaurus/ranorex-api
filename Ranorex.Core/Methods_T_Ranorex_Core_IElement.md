# IElement Methods

> **Summary:** Returns an adapter of the specified type for the element.


| | IElement Methods |
|---|---|

 
The [IElement](T_Ranorex_Core_IElement.md) type exposes the following members.
 Methods 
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
 IElement Interface Ranorex.Core Namespace