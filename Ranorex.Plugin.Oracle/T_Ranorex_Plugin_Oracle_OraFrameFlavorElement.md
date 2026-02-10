# OraFrameFlavorElement Class

> **Summary:** [Missing <summary> documentation for "T:Ranorex.Plugin.Oracle.OraFrameFlavorElement"]


| | OraFrameFlavorElement Class |
|---|---|

 
> **Summary:** [Missing <summary> documentation for "T:Ranorex.Plugin.Oracle.OraFrameFlavorElement"]
 Inheritance Hierarchy System Object 
 System MarshalByRefObject 
 Ranorex.Core FlavorElement 
 OraDrawnFlavorElement 
 Ranorex.Plugin.Oracle OraFrameFlavorElement 
 Namespace: Ranorex.Plugin.Oracle 
 Assembly: Ranorex.Plugin.Java (in Ranorex.Plugin.Java.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class OraFrameFlavorElement : OraDrawnFlavorElementPublic Class OraFrameFlavorElement
	Inherits OraDrawnFlavorElement
```

 
The OraFrameFlavorElement type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [DontCache](../Ranorex.Core/P_Ranorex_Core_FlavorElement_DontCache.md) | Indicates that the element should not be cached. Defaults to false. (Inherited from [FlavorElement](../Ranorex.Core/T_Ranorex_Core_FlavorElement.md).) |
| | [ElementRectangle](P_Ranorex_Plugin_Oracle_OraFrameFlavorElement_ElementRectangle.md) | (Overrides OraDrawnFlavorElement.ElementRectangle .) |
| | [EnsureVisibleBehavior](../Ranorex.Core/P_Ranorex_Core_FlavorElement_EnsureVisibleBehavior.md) | Describes how [EnsureVisible ](../Ranorex.Core/M_Ranorex_Core_Element_EnsureVisible.md) calls are forwarded to a [FlavorElement](../Ranorex.Core/T_Ranorex_Core_FlavorElement.md). (Inherited from [FlavorElement](../Ranorex.Core/T_Ranorex_Core_FlavorElement.md).) |
| | [EvaluateExpensiveAttributes](../Ranorex.Core/P_Ranorex_Core_FlavorElement_EvaluateExpensiveAttributes.md) | Gets a value indicating whether expensive attributes should be evaluated. (Inherited from [FlavorElement](../Ranorex.Core/T_Ranorex_Core_FlavorElement.md).) |
| | [Flavor](../Ranorex.Core/P_Ranorex_Core_FlavorElement_Flavor.md) | The flavor of the flavor element. (Inherited from [FlavorElement](../Ranorex.Core/T_Ranorex_Core_FlavorElement.md).) |
| | [FlavorName](../Ranorex.Core/P_Ranorex_Core_FlavorElement_FlavorName.md) | The flavor name of the flavor element. (Inherited from [FlavorElement](../Ranorex.Core/T_Ranorex_Core_FlavorElement.md).) |
| | [ForceGeometricSearchAll](../Ranorex.Core/P_Ranorex_Core_FlavorElement_ForceGeometricSearchAll.md) | Determines if the ElementRectangle is expected to be outside the bounds of its parent rectangle, and might be invisible. Forces FindChildFromPointByRectangle() to switch to 'search all' behavior. (Inherited from [FlavorElement](../Ranorex.Core/T_Ranorex_Core_FlavorElement.md).) |
| | [IsUidDomainRoot](../Ranorex.Core/P_Ranorex_Core_FlavorElement_IsUidDomainRoot.md) | Gets a value indicating whether this flavor element can act as a unique id domain root. (Inherited from [FlavorElement](../Ranorex.Core/T_Ranorex_Core_FlavorElement.md).) |
| | [MinPathAttributes](../Ranorex.Core/P_Ranorex_Core_FlavorElement_MinPathAttributes.md) | Indicates that the minimum number of attributes to use when creating an RxPath location step for this element. Defaults to 0. (Inherited from [FlavorElement](../Ranorex.Core/T_Ranorex_Core_FlavorElement.md).) |
| | [SupportsNativePathSearch](../Ranorex.Core/P_Ranorex_Core_FlavorElement_SupportsNativePathSearch.md) | Indicates whether this flavor element supports searching for native RxPaths (Inherited from [FlavorElement](../Ranorex.Core/T_Ranorex_Core_FlavorElement.md).) |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [AddFrameAwtChildComponents](M_Ranorex_Plugin_Oracle_OraFrameFlavorElement_AddFrameAwtChildComponents.md) | |
| | [CanReplace](../Ranorex.Core/M_Ranorex_Core_FlavorElement_CanReplace.md) | Returns a value specifying if this flavor element can replace elem . (Inherited from [FlavorElement](../Ranorex.Core/T_Ranorex_Core_FlavorElement.md).) |
| | [CreateObjRef](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.createobjref#System_MarshalByRefObject_CreateObjRef_System_Type_) | Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetAttributeValue](M_Ranorex_Plugin_Oracle_OraFrameFlavorElement_GetAttributeValue.md) | (Overrides OraDrawnFlavorElement.GetAttributeValue(Element, String) .) |
| | [GetChildLineageFromUid](../Ranorex.Core/M_Ranorex_Core_FlavorElement_GetChildLineageFromUid.md) | Gets the child lineage from the current element to the element with the given unique id. (Inherited from [FlavorElement](../Ranorex.Core/T_Ranorex_Core_FlavorElement.md).) |
| | [GetChildLineagesFromPath](../Ranorex.Core/M_Ranorex_Core_FlavorElement_GetChildLineagesFromPath.md) | Gets the child lineages from the current element to the elements with the given RxPath. (Inherited from [FlavorElement](../Ranorex.Core/T_Ranorex_Core_FlavorElement.md).) |
| | [GetDynamicDescriptors](../Ranorex.Core/M_Ranorex_Core_FlavorElement_GetDynamicDescriptors.md) | Gets the descriptors for the dynamic attributes and actions that the element supports. (Inherited from [FlavorElement](../Ranorex.Core/T_Ranorex_Core_FlavorElement.md).) |
| | [GetElementCapabilities](M_Ranorex_Plugin_Oracle_OraFrameFlavorElement_GetElementCapabilities.md) | (Overrides OraDrawnFlavorElement.GetElementCapabilities(Element, Role , String , String ) .) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetInitialValues](../Ranorex.Core/M_Ranorex_Core_FlavorElement_GetInitialValues.md) | Gets the initial cacheable values which are then stored in the active cache session, if any. (Inherited from [FlavorElement](../Ranorex.Core/T_Ranorex_Core_FlavorElement.md).) |
| | [GetLifetimeService](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.getlifetimeservice#System_MarshalByRefObject_GetLifetimeService) | Retrieves the current lifetime service object that controls the lifetime policy for this instance. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [GetRuntimeTokenValues](M_Ranorex_Plugin_Oracle_OraFrameFlavorElement_GetRuntimeTokenValues.md) | (Overrides OraDrawnFlavorElement.GetRuntimeTokenValues .) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [HitTest](../Ranorex.Core/M_Ranorex_Core_FlavorElement_HitTest.md) | Performs an optional hit test on a point within the element's rectangle. The default implementation returns 'true'. (Inherited from [FlavorElement](../Ranorex.Core/T_Ranorex_Core_FlavorElement.md).) |
| | [InitializeLifetimeService](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.initializelifetimeservice#System_MarshalByRefObject_InitializeLifetimeService) | Obtains a lifetime service object to control the lifetime policy for this instance. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [IsEqual](../Ranorex.Core/M_Ranorex_Core_FlavorElement_IsEqual.md) | Compares to flavor elements. This should be implemented using the best comparison method available. (Inherited from [FlavorElement](../Ranorex.Core/T_Ranorex_Core_FlavorElement.md).) |
| | [MemberwiseClone ](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone(Boolean)](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.memberwiseclone#System_MarshalByRefObject_MemberwiseClone_System_Boolean_) | Creates a shallow copy of the current [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject) object. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Plugin.Oracle Namespace