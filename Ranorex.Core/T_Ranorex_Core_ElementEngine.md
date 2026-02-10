# ElementEngine Class

> **Summary:** The ElementEngine is a singleton which controls element tree construction, element lifecycle, and manages all flavors and capabilities registered by the plugins.


| | ElementEngine Class |
|---|---|

 
> **Summary:** The ElementEngine is a singleton which controls element tree construction, element lifecycle, and manages all flavors and capabilities registered by the plugins.
 Inheritance Hierarchy System Object 
 System MarshalByRefObject 
 Ranorex.Core ElementEngine 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic sealed class ElementEngine : MarshalByRefObjectPublic NotInheritable Class ElementEngine
	Inherits MarshalByRefObject
```

 
The ElementEngine type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [AdapterTypes](P_Ranorex_Core_ElementEngine_AdapterTypes.md) | All adapater types registered by plugins, retrievable by the [Name](P_Ranorex_Core_Descriptor_Name.md) of their corresponding [Capability](T_Ranorex_Core_Capability.md). |
| | [Capabilities](P_Ranorex_Core_ElementEngine_Capabilities.md) | All capabilities registered by plugins including all standard roles, retrievable by their [Name](P_Ranorex_Core_Descriptor_Name.md). |
| | [CapabilityLookup](P_Ranorex_Core_ElementEngine_CapabilityLookup.md) | A lookup table that provides a mapping from a capability's [Name](P_Ranorex_Core_Descriptor_Name.md), [DisplayName](P_Ranorex_Core_Descriptor_DisplayName.md), [ShortName](P_Ranorex_Core_Capability_ShortName.md), and [ShortDisplayName](P_Ranorex_Core_Capability_ShortDisplayName.md) to the corresponding capability. |
| | [Flavors](P_Ranorex_Core_ElementEngine_Flavors.md) | All flavors registered by plugins, retrievable by their [Name](P_Ranorex_Core_Flavor_Name.md). |
| | [GlueRules](P_Ranorex_Core_ElementEngine_GlueRules.md) | The complete list of tree construction rules registered by the plugins. |
| | [Instance](P_Ranorex_Core_ElementEngine_Instance.md) | Retrieves the instance of the element engine. |
| | [IsLicensed](P_Ranorex_Core_ElementEngine_IsLicensed.md) | Gets a value indicating whether a valid Ranorex license has already been acquired for this process. |
| | [RootElement](P_Ranorex_Core_ElementEngine_RootElement.md) | The root element of the element tree. |
| | [TimeoutEpsilon](P_Ranorex_Core_ElementEngine_TimeoutEpsilon.md) | Gets or sets the time used for internal sleep operations in between find operations using a timeout. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [CreateObjRef](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.createobjref#System_MarshalByRefObject_CreateObjRef_System_Type_) | Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetLifetimeService](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.getlifetimeservice#System_MarshalByRefObject_GetLifetimeService) | Retrieves the current lifetime service object that controls the lifetime policy for this instance. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [GetProductFeatures](M_Ranorex_Core_ElementEngine_GetProductFeatures.md) | Gets the features supported by the currently used license. |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [InitializeLifetimeService](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.initializelifetimeservice#System_MarshalByRefObject_InitializeLifetimeService) | Obtains a lifetime service object to control the lifetime policy for this instance. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [MemberwiseClone ](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone(Boolean)](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.memberwiseclone#System_MarshalByRefObject_MemberwiseClone_System_Boolean_) | Creates a shallow copy of the current [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject) object. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [Register(Capability)](M_Ranorex_Core_ElementEngine_Register.md) | Registers a capability with the element engine. |
| | [Register(Flavor)](M_Ranorex_Core_ElementEngine_Register_1.md) | Registers a new flavor with the element engine. |
| | [Register(LineageGlueRule)](M_Ranorex_Core_ElementEngine_Register_2.md) | Registers a tree construction rule with the element engine. |
| | [Register(String, Type)](M_Ranorex_Core_ElementEngine_Register_3.md) | Registers an adapter type for a given capability name with the element engine. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [WaitForValidLicense ](M_Ranorex_Core_ElementEngine_WaitForValidLicense.md) | Waits for valid license to become available. |
| | [WaitForValidLicense(Duration, Duration)](M_Ranorex_Core_ElementEngine_WaitForValidLicense_1.md) | Waits for valid license to become available. |

 Top See Also 
#### Reference
 Ranorex.Core Namespace