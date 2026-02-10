# Element Class

> **Summary:** Represents an UI item in the global UI tree. Instances of this class dynamically implement a Role and optional Capabilities, as well as numerous standard properties.


| | Element Class |
|---|---|

 
> **Summary:** Represents an UI item in the global UI tree. Instances of this class dynamically implement a Role and optional Capabilities, as well as numerous standard properties.
 Inheritance Hierarchy System Object 
 System MarshalByRefObject 
 Ranorex.Core Element 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[SerializableAttribute]
[TypeConverterAttribute(typeof(ExpandableObjectConverter))]
public class Element : MarshalByRefObject, IElement, 
	ISerializable<SerializableAttribute>
<TypeConverterAttribute(GetType(ExpandableObjectConverter))>
Public Class Element
	Inherits MarshalByRefObject
	Implements IElement, ISerializable
```

 
The Element type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [Element](M_Ranorex_Core_Element__ctor.md) | For Ranorex internal use only. Initializes a new instance of the Element class. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Actions](P_Ranorex_Core_Element_Actions.md) | A list of actions the element supports. This list is aggregated from the role and the capabilities. |
| | [Attributes](P_Ranorex_Core_Element_Attributes.md) | A list of attributes the element supports. This list is aggregated from the role and the capabilities. |
| | [Capabilities](P_Ranorex_Core_Element_Capabilities.md) | The list of the capabilities the element has. |
| | [ChildIndex](P_Ranorex_Core_Element_ChildIndex.md) | The index of this element in the parent's child list. Is '-1' if the index is unknown. |
| | [Children](P_Ranorex_Core_Element_Children.md) | The list of children the element has. |
| | [ClientRectangle](P_Ranorex_Core_Element_ClientRectangle.md) | The bounding rectangle of the element, relative to the parent. |
| | [DynamicCapability](P_Ranorex_Core_Element_DynamicCapability.md) | Gets a capability providing dynamic attributes and actions that the element supports. |
| | [Enabled](P_Ranorex_Core_Element_Enabled.md) | True if the element is enabled. |
| | [FlavorElement](P_Ranorex_Core_Element_FlavorElement.md) | The flavor element associated with the element. This can be null , for example when using static snapshots. |
| | [FlavorName](P_Ranorex_Core_Element_FlavorName.md) | The name of the flavor this element belongs to. |
| | [HasFocus](P_Ranorex_Core_Element_HasFocus.md) | True if the element has the focus. |
| | [IsRemote](P_Ranorex_Core_Element_IsRemote.md) | Gets a value indicating whether the element resides on a remote device. |
| | [IsSnapshot](P_Ranorex_Core_Element_IsSnapshot.md) | Gets a value indicating whether this instance is a snapshot. |
| | [Item](P_Ranorex_Core_Element_Item.md) | Indexer for attribute access. |
| | [Limitations](P_Ranorex_Core_Element_Limitations.md) | Gets a list of technology specify limitations that are associated with this element. |
| | [Location](P_Ranorex_Core_Element_Location.md) | The location of the element, relative to its parent. |
| | [Parent](P_Ranorex_Core_Element_Parent.md) | The parent of the element. |
| | [PreferredCapability](P_Ranorex_Core_Element_PreferredCapability.md) | The preferred capability of the element. |
| | [Role](P_Ranorex_Core_Element_Role.md) | The role of the element (= main capability). |
| | [ScreenLocation](P_Ranorex_Core_Element_ScreenLocation.md) | The location of the element in screen coordinates. |
| | [ScreenRectangle](P_Ranorex_Core_Element_ScreenRectangle.md) | The bounding rectangle of the element in screen coordinates. |
| | [Size](P_Ranorex_Core_Element_Size.md) | The (x,y) size of element. |
| | [TopLevelAncestor](P_Ranorex_Core_Element_TopLevelAncestor.md) | The top-level ancestor of the element. |
| | [Valid](P_Ranorex_Core_Element_Valid.md) | Returns true if the element is believed to be valid. |
| | [Visible](P_Ranorex_Core_Element_Visible.md) | True if the element is visible. |

 Top Methods 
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

 Top Operators 
| | Name | Description |
|---|---|---|
| | [ (String to Element)](M_Ranorex_Core_Element_op_Implicit.md) | Implicitly converts a string to an element instance by searching the root. |

 Top See Also 
#### Reference
 Ranorex.Core Namespace