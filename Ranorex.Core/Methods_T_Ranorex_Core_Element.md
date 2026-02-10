# Element Methods

> **Summary:** Returns an adapter of the specified type for the element.


| | Element Methods |
|---|---|

 
The [Element](T_Ranorex_Core_Element.md) type exposes the following members.
 Methods 
| | Name | Description |
|---|---|---|
| | [As T ](M_Ranorex_Core_Element_As__1.md) | Returns an adapter of the specified type for the element. |
| | [CaptureCompressedImage](M_Ranorex_Core_Element_CaptureCompressedImage.md) | Captures a PNG image of the element. |
| | [CreateObjRef](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.createobjref#System_MarshalByRefObject_CreateObjRef_System_Type_) | Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [EnsureVisible](M_Ranorex_Core_Element_EnsureVisible.md) | Tries to make the element visible to the user. This is usually accomplished by bringing the element or one of its ancestors to foreground. |
| | [Equals(Object)](M_Ranorex_Core_Element_Equals_1.md) | Compares the element to an object. (Overrides [Object Equals(Object)](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_).) |
| | [Equals(Element, Element)](M_Ranorex_Core_Element_Equals.md) | Returns true if the two instances are considered equal. |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Find(RxPath)](M_Ranorex_Core_Element_Find.md) | Applies a Ranorex Path to the element. |
| | [Find(RxPath, Duration)](M_Ranorex_Core_Element_Find_1.md) | Applies a Ranorex Path to the element. |
| | [FindFromPoint(Point)](M_Ranorex_Core_Element_FindFromPoint.md) | Find an element by screen location. The found element is a descendant of this instance or this instance itself. |
| | [FindFromPoint(Point, RxPath )](M_Ranorex_Core_Element_FindFromPoint_1.md) | Find an element by screen location and build its RxPath. The found element is a descendant of this instance or this instance itself. |
| | [FindFromUid](M_Ranorex_Core_Element_FindFromUid.md) | Finds a descendant element by its unique identifier attribute (defined by the owner flavor UidAttribute name). |
| | [FindSingle(RxPath)](M_Ranorex_Core_Element_FindSingle.md) | Applies a Ranorex Path to the element. |
| | [FindSingle(RxPath, Duration)](M_Ranorex_Core_Element_FindSingle_1.md) | Applies a Ranorex Path to the element. |
| | [Focus](M_Ranorex_Core_Element_Focus.md) | Tries to set the focus on the element. |
| | [FromPath](M_Ranorex_Core_Element_FromPath.md) | Converts a string to an element instance by searching the root. |
| | [GetAttributeValue](M_Ranorex_Core_Element_GetAttributeValue.md) | Returns the value of an attribute. |
| | [GetAttributeValueText(String)](M_Ranorex_Core_Element_GetAttributeValueText.md) | Returns the value of an attribute converted to its string representation. |
| | [GetAttributeValueText(String, Regex)](M_Ranorex_Core_Element_GetAttributeValueText_1.md) | Returns the value of an attribute converted to its string representation. If a regex is provided, only the part of the string representation matching the regular expression is returned. |
| | [GetHashCode](M_Ranorex_Core_Element_GetHashCode.md) | Default implementation override. (Overrides [Object GetHashCode ](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode).) |
| | [GetLifetimeService](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.getlifetimeservice#System_MarshalByRefObject_GetLifetimeService) | Retrieves the current lifetime service object that controls the lifetime policy for this instance. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [GetObjectData](M_Ranorex_Core_Element_GetObjectData.md) | For Ranorex internal use only. Populates a [SerializationInfo](https://docs.microsoft.com/dotnet/api/system.runtime.serialization.serializationinfo) with the data needed to serialize the target object. |
| | [GetPath(PathBuildMode)](M_Ranorex_Core_Element_GetPath.md) | Builds an absolute RxPath to the element. |
| | [GetPath(PathBuildMode, Element)](M_Ranorex_Core_Element_GetPath_1.md) | Builds an RxPath to the element, relative to another element. |
| | [GetRobustPath](M_Ranorex_Core_Element_GetRobustPath.md) | Builds an absolute RxPath to the element. |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [HasCapability](M_Ranorex_Core_Element_HasCapability.md) | Tests if the element possesses a certain capability (or role), by name. |
| | [InitializeLifetimeService](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.initializelifetimeservice#System_MarshalByRefObject_InitializeLifetimeService) | Obtains a lifetime service object to control the lifetime policy for this instance. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [InvokeAction](M_Ranorex_Core_Element_InvokeAction.md) | Invokes an action on the element. |
| | [InvokeActionWithText](M_Ranorex_Core_Element_InvokeActionWithText.md) | Invokes an action on the element. |
| | [IsAncestor](M_Ranorex_Core_Element_IsAncestor.md) | Determines whether the current element is an ancestor of the specified child element. |
| | [IsEqual](M_Ranorex_Core_Element_IsEqual.md) | Compares two elements by comparing their flavor elements or their screen rectangles if no flavor comparison is possible. |
| | [MemberwiseClone ](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone(Boolean)](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.memberwiseclone#System_MarshalByRefObject_MemberwiseClone_System_Boolean_) | Creates a shallow copy of the current [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject) object. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [SetAttributeValue(String, Object)](M_Ranorex_Core_Element_SetAttributeValue.md) | Sets the value of an attribute. |
| | [SetAttributeValue(String, String)](M_Ranorex_Core_Element_SetAttributeValue_1.md) | Sets the value of an attribute. |
| | [ToString](M_Ranorex_Core_Element_ToString.md) | Returns a [String](https://docs.microsoft.com/dotnet/api/system.string) that represents the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Overrides [Object ToString ](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString).) |
| | [TryFindSingle(RxPath, Element )](M_Ranorex_Core_Element_TryFindSingle.md) | Tries to apply a Ranorex Path to the element. |
| | [TryFindSingle(RxPath, Duration, Element )](M_Ranorex_Core_Element_TryFindSingle_1.md) | Tries to apply a Ranorex Path to the element. |

 Top See Also 
#### Reference
 Element Class Ranorex.Core Namespace