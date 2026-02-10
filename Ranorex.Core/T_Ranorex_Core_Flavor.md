# Flavor Class

> **Summary:** Represents a flavor.


| | Flavor Class |
|---|---|

 
> **Summary:** Represents a flavor.
 Inheritance Hierarchy System Object 
 System MarshalByRefObject 
 Ranorex.Core Flavor 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic abstract class Flavor : MarshalByRefObjectPublic MustInherit Class Flavor
	Inherits MarshalByRefObject
```

 
The Flavor type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [Flavor(String, String)](M_Ranorex_Core_Flavor__ctor.md) | Creates a new flavor. |
| | [Flavor(String, String, String)](M_Ranorex_Core_Flavor__ctor_1.md) | Creates a new flavor. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [BaseFlavor](P_Ranorex_Core_Flavor_BaseFlavor.md) | Gets the instance of the flavor this flavor derives from. (Or null if this is not the case). |
| | [BaseFlavorName](P_Ranorex_Core_Flavor_BaseFlavorName.md) | The name of the flavor this flavor derives from. |
| | [Description](P_Ranorex_Core_Flavor_Description.md) | The optional descritpion of the flavor. |
| | [DisplayName](P_Ranorex_Core_Flavor_DisplayName.md) | The name of instance the descriptor refers to, with arbitrary casing. |
| | [Enabled](P_Ranorex_Core_Flavor_Enabled.md) | Enables or disables the flavor. |
| | [GlueRules](P_Ranorex_Core_Flavor_GlueRules.md) | The list of glue rules for the flavor. |
| | [Name](P_Ranorex_Core_Flavor_Name.md) | The name of the flavor. |
| | [UidAttributeName](P_Ranorex_Core_Flavor_UidAttributeName.md) | The name of the attribute for this flavor which acts as a unique identifier for an element or null if the flavor has no uid attribute. |
| | [UseDesktopImageCapture](P_Ranorex_Core_Flavor_UseDesktopImageCapture.md) | Defines whether capturing screenshots from elements of this flavor should use the desktop capturing method. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [CreateObjRef](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.createobjref#System_MarshalByRefObject_CreateObjRef_System_Type_) | Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetLifetimeService](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.getlifetimeservice#System_MarshalByRefObject_GetLifetimeService) | Retrieves the current lifetime service object that controls the lifetime policy for this instance. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [InheritsFrom](M_Ranorex_Core_Flavor_InheritsFrom.md) | Test whether the current flavor inherits from a flavor with the given name. |
| | [InitializeLifetimeService](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.initializelifetimeservice#System_MarshalByRefObject_InitializeLifetimeService) | Obtains a lifetime service object to control the lifetime policy for this instance. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [MemberwiseClone ](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone(Boolean)](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.memberwiseclone#System_MarshalByRefObject_MemberwiseClone_System_Boolean_) | Creates a shallow copy of the current [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject) object. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [OnGlueRuleRegistered](M_Ranorex_Core_Flavor_OnGlueRuleRegistered.md) | Raises the [GlueRuleRegistered](E_Ranorex_Core_Flavor_GlueRuleRegistered.md) event. |
| | [ToString](M_Ranorex_Core_Flavor_ToString.md) | The name of the flavor. (Overrides [Object ToString ](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString).) |

 Top Events 
| | Name | Description |
|---|---|---|
| | [GlueRuleRegistered](E_Ranorex_Core_Flavor_GlueRuleRegistered.md) | Occurs when a glue rule is registered. |

 Top See Also 
#### Reference
 Ranorex.Core Namespace