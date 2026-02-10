# FlavorElement Class

> **Summary:** A container for flavor-specific element data which handles the default element properties.


| | FlavorElement Class |
|---|---|

 
> **Summary:** A container for flavor-specific element data which handles the default element properties.
 Inheritance Hierarchy System Object 
 System MarshalByRefObject 
 Ranorex.Core FlavorElement 
 Ranorex.Plugin.CustomControls.PosListBox WinFormsPosListBoxItemCellFlavorElement 
 Ranorex.Plugin.CustomControls.PosListBox WinFormsPosListBoxItemFlavorElement 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[SerializableAttribute]
public abstract class FlavorElement : MarshalByRefObject<SerializableAttribute>
Public MustInherit Class FlavorElement
	Inherits MarshalByRefObject
```

 
The FlavorElement type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [FlavorElement](M_Ranorex_Core_FlavorElement__ctor.md) | Creates a new flavor element. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [DontCache](P_Ranorex_Core_FlavorElement_DontCache.md) | Indicates that the element should not be cached. Defaults to false. |
| | [ElementRectangle](P_Ranorex_Core_FlavorElement_ElementRectangle.md) | The client or screen rectangle of the flavor element depending on the value returned by [IsClientRectangle](P_Ranorex_Core_FlavorElement_IsClientRectangle.md). |
| | [Enabled](P_Ranorex_Core_FlavorElement_Enabled.md) | True if the element is enabled. If the element cannot be enabled or disabled, return true. |
| | [EnsureVisibleBehavior](P_Ranorex_Core_FlavorElement_EnsureVisibleBehavior.md) | Describes how [EnsureVisible ](M_Ranorex_Core_Element_EnsureVisible.md) calls are forwarded to a FlavorElement . |
| | [EvaluateExpensiveAttributes](P_Ranorex_Core_FlavorElement_EvaluateExpensiveAttributes.md) | Gets a value indicating whether expensive attributes should be evaluated. |
| | [Flavor](P_Ranorex_Core_FlavorElement_Flavor.md) | The flavor of the flavor element. |
| | [FlavorName](P_Ranorex_Core_FlavorElement_FlavorName.md) | The flavor name of the flavor element. |
| | [ForceGeometricSearchAll](P_Ranorex_Core_FlavorElement_ForceGeometricSearchAll.md) | Determines if the ElementRectangle is expected to be outside the bounds of its parent rectangle, and might be invisible. Forces FindChildFromPointByRectangle() to switch to 'search all' behavior. |
| | [HasFocus](P_Ranorex_Core_FlavorElement_HasFocus.md) | True if the element has the focus. |
| | [IsClientRectangle](P_Ranorex_Core_FlavorElement_IsClientRectangle.md) | Determines if the ElementRectangle property returns client or screen coordinates. |
| | [IsUidDomainRoot](P_Ranorex_Core_FlavorElement_IsUidDomainRoot.md) | Gets a value indicating whether this flavor element can act as a unique id domain root. |
| | [MinPathAttributes](P_Ranorex_Core_FlavorElement_MinPathAttributes.md) | Indicates that the minimum number of attributes to use when creating an RxPath location step for this element. Defaults to 0. |
| | [SupportsNativePathSearch](P_Ranorex_Core_FlavorElement_SupportsNativePathSearch.md) | Indicates whether this flavor element supports searching for native RxPaths |
| | [Valid](P_Ranorex_Core_FlavorElement_Valid.md) | True if the flavor element is still valid. |
| | [Visible](P_Ranorex_Core_FlavorElement_Visible.md) | True if the element is visible. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [AssertArgumentType(Type, Object)](M_Ranorex_Core_FlavorElement_AssertArgumentType.md) | Validates the type of an argument. |
| | [AssertArgumentType(Type, Object, Boolean)](M_Ranorex_Core_FlavorElement_AssertArgumentType_1.md) | Validates the type of an argument. |
| | [AssertArgumentTypes( Type , Object )](M_Ranorex_Core_FlavorElement_AssertArgumentTypes.md) | Validates a list of argument objects against a list of types. |
| | [AssertArgumentTypes( Type , Object , Boolean )](M_Ranorex_Core_FlavorElement_AssertArgumentTypes_1.md) | Validates a list of argument objects against a list of types. |
| | [CanReplace](M_Ranorex_Core_FlavorElement_CanReplace.md) | Returns a value specifying if this flavor element can replace elem . |
| | [CreateObjRef](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.createobjref#System_MarshalByRefObject_CreateObjRef_System_Type_) | Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [EnsureVisible](M_Ranorex_Core_FlavorElement_EnsureVisible.md) | Ensures that the flavor element is visible. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Focus](M_Ranorex_Core_FlavorElement_Focus.md) | Focuses the flavor element, if possible. |
| | [GetAttributeValue](M_Ranorex_Core_FlavorElement_GetAttributeValue.md) | Needs to be implemented for attribute value read access. |
| | [GetChildLineageFromPoint](M_Ranorex_Core_FlavorElement_GetChildLineageFromPoint.md) | Returns a list of flavor elements that is the lineage to the flavor element at the specified screen location. |
| | [GetChildLineageFromUid](M_Ranorex_Core_FlavorElement_GetChildLineageFromUid.md) | Gets the child lineage from the current element to the element with the given unique id. |
| | [GetChildLineagesFromPath](M_Ranorex_Core_FlavorElement_GetChildLineagesFromPath.md) | Gets the child lineages from the current element to the elements with the given RxPath. |
| | [GetDynamicDescriptors](M_Ranorex_Core_FlavorElement_GetDynamicDescriptors.md) | Gets the descriptors for the dynamic attributes and actions that the element supports. |
| | [GetElementCapabilities](M_Ranorex_Core_FlavorElement_GetElementCapabilities.md) | Supplies the role, a list of capabilities and a preferred capability names to the caller. This method called when building a new element from the flavor element. |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetInitialValues](M_Ranorex_Core_FlavorElement_GetInitialValues.md) | Gets the initial cacheable values which are then stored in the active cache session, if any. |
| | [GetLifetimeService](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.getlifetimeservice#System_MarshalByRefObject_GetLifetimeService) | Retrieves the current lifetime service object that controls the lifetime policy for this instance. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [GetRuntimeTokenValues](M_Ranorex_Core_FlavorElement_GetRuntimeTokenValues.md) | Gets the runtime token values. This must be implemented by the flavors. |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [HitTest](M_Ranorex_Core_FlavorElement_HitTest.md) | Performs an optional hit test on a point within the element's rectangle. The default implementation returns 'true'. |
| | [InitializeLifetimeService](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.initializelifetimeservice#System_MarshalByRefObject_InitializeLifetimeService) | Obtains a lifetime service object to control the lifetime policy for this instance. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [InvokeAction](M_Ranorex_Core_FlavorElement_InvokeAction.md) | Needs to be implemented for element action invocation. |
| | [IsEqual](M_Ranorex_Core_FlavorElement_IsEqual.md) | Compares to flavor elements. This should be implemented using the best comparison method available. |
| | [MemberwiseClone ](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone(Boolean)](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.memberwiseclone#System_MarshalByRefObject_MemberwiseClone_System_Boolean_) | Creates a shallow copy of the current [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject) object. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [SetAttributeValue](M_Ranorex_Core_FlavorElement_SetAttributeValue.md) | Needs to be implemented for attribute value write access. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core Namespace