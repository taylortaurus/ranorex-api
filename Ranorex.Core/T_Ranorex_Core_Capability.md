# Capability Class

> **Summary:** A capability is a logical grouping of actions and attributes which belong together.


| | Capability Class |
|---|---|

 
> **Summary:** A capability is a logical grouping of actions and attributes which belong together.
 Inheritance Hierarchy System Object 
 Ranorex.Core Descriptor 
 Ranorex.Core Capability 
 Ranorex.Core Role 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[SerializableAttribute]
public class Capability : Descriptor, IEquatable<Capability><SerializableAttribute>
Public Class Capability
	Inherits Descriptor
	Implements IEquatable(Of Capability)
```

 
The Capability type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [Capability(String, String, String, Image, Boolean, IList ActionDescriptor , IList AttributeDescriptor )](M_Ranorex_Core_Capability__ctor_1.md) | Creates a new capability. |
| | [Capability(String, String, Image, Boolean, IList ActionDescriptor , IList AttributeDescriptor , String, String)](M_Ranorex_Core_Capability__ctor.md) | Creates a new capability. |
| | [Capability(String, String, String, Image, Boolean, IList ActionDescriptor , IList AttributeDescriptor , String, String)](M_Ranorex_Core_Capability__ctor_2.md) | Creates a new capability. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Actions](P_Ranorex_Core_Capability_Actions.md) | A list of actions, provided as a by-name dictionary. |
| | [Attributes](P_Ranorex_Core_Capability_Attributes.md) | A list of attributes, provided as a by-name dictionary. |
| | [ContentAttributeName](P_Ranorex_Core_Capability_ContentAttributeName.md) | The name of the attribute for this capability which represents the content of an element. or null if the capability has no content attribute. |
| | [Description](P_Ranorex_Core_Descriptor_Description.md) | The description of instance the descriptor refers to. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [DisplayName](P_Ranorex_Core_Descriptor_DisplayName.md) | The name of the instance the descriptor refers to, with arbitrary casing. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Icon](P_Ranorex_Core_Capability_Icon.md) | An icon representing the capability. Should be 16x16 pixels. |
| | [IsUsefulContainer](P_Ranorex_Core_Capability_IsUsefulContainer.md) | If true, the capability represents, from a user interface perspective, a useful/logical container. |
| | [LabelAttributeName](P_Ranorex_Core_Capability_LabelAttributeName.md) | The name of the attribute for this capability which acts as a label for an element. or null if the capability has no label attribute. |
| | [Name](P_Ranorex_Core_Descriptor_Name.md) | The name of the instance the descriptor refers to. This is enforced to be lower-case. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [ShortDisplayName](P_Ranorex_Core_Capability_ShortDisplayName.md) | The shorthand display name of this capability. |
| | [ShortName](P_Ranorex_Core_Capability_ShortName.md) | The shorthand name of this capability. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [CompareTo](M_Ranorex_Core_Descriptor_CompareTo.md) | Compares the current descriptor with another descriptor. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Equals(Object)](M_Ranorex_Core_Capability_Equals_1.md) | Determines whether the specified [Object](https://docs.microsoft.com/dotnet/api/system.object) is equal to this instance. (Overrides [Descriptor Equals(Object)](M_Ranorex_Core_Descriptor_Equals_1.md).) |
| | [Equals(Capability)](M_Ranorex_Core_Capability_Equals.md) | Indicates whether the current object is equal to another object of the same type. |
| | [Equals(Descriptor)](M_Ranorex_Core_Descriptor_Equals.md) | Indicates whether the current object is equal to another object of the same type. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](M_Ranorex_Core_Capability_GetHashCode.md) | Returns a hash code for this instance. (Overrides [Descriptor GetHashCode ](M_Ranorex_Core_Descriptor_GetHashCode.md).) |
| | [GetPredefinedCapabilities](M_Ranorex_Core_Capability_GetPredefinedCapabilities.md) | Returns a list of predefined capabilites. |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](M_Ranorex_Core_Capability_ToString.md) | To string. (Overrides [Descriptor ToString ](M_Ranorex_Core_Descriptor_ToString.md).) |

 Top Operators 
| | Name | Description |
|---|---|---|
| | [Equality](M_Ranorex_Core_Capability_op_Equality.md) | Implements the operator ==. |
| | [Inequality](M_Ranorex_Core_Capability_op_Inequality.md) | Implements the operator !=. |

 Top Fields 
| | Name | Description |
|---|---|---|
| | [Checkable](F_Ranorex_Core_Capability_Checkable.md) | Represents a check box that allows the user to select a true or false condition. |
| | [DynamicCapabilityDisplayName](F_Ranorex_Core_Capability_DynamicCapabilityDisplayName.md) | Defines the name for the "Dynamic" capability, providing dynamic attributes and actions of an element. |

 Top See Also 
#### Reference
 Ranorex.Core Namespace