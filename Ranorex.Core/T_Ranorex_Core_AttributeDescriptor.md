# AttributeDescriptor Class

> **Summary:** A descriptor for element attributes.


| | AttributeDescriptor Class |
|---|---|

 
> **Summary:** A descriptor for element attributes.
 Inheritance Hierarchy System Object 
 Ranorex.Core Descriptor 
 Ranorex.Core AttributeDescriptor 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[SerializableAttribute]
public class AttributeDescriptor : Descriptor<SerializableAttribute>
Public Class AttributeDescriptor
	Inherits Descriptor
```

 
The AttributeDescriptor type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [AttributeDescriptor(String, String, Type, Int32)](M_Ranorex_Core_AttributeDescriptor__ctor.md) | Creates a new (read-only) element attribute descriptor. |
| | [AttributeDescriptor(String, String, Type, Int32, Boolean)](M_Ranorex_Core_AttributeDescriptor__ctor_1.md) | Creates a new element attribute descriptor. |
| | [AttributeDescriptor(String, String, Type, Int32, Boolean, Int32)](M_Ranorex_Core_AttributeDescriptor__ctor_2.md) | Creates a new element attribute descriptor. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Container](P_Ranorex_Core_AttributeDescriptor_Container.md) | Gets the capability containing this attribute. |
| | [Description](P_Ranorex_Core_Descriptor_Description.md) | The description of instance the descriptor refers to. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [DisplayName](P_Ranorex_Core_Descriptor_DisplayName.md) | The name of the instance the descriptor refers to, with arbitrary casing. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Name](P_Ranorex_Core_Descriptor_Name.md) | The name of the instance the descriptor refers to. This is enforced to be lower-case. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [ReadOnly](P_Ranorex_Core_AttributeDescriptor_ReadOnly.md) | Gets a value specifying if the attribute value is read-only. |
| | [TruncationLength](P_Ranorex_Core_AttributeDescriptor_TruncationLength.md) | Gets or sets the maximum length of the string representation of an attribute value when used in RxPaths. If the length of the string representation of the attribute value is greater than this value, the string representation is truncated at the next word boundary (extending truncation length up to 100% of the configured value) and converted to a StartsWith expression. |
| | [ValueType](P_Ranorex_Core_AttributeDescriptor_ValueType.md) | The type of the attribute value. The type should provide a useful ToString() implementation, and additionally, a useful explicit cast from [String](https://docs.microsoft.com/dotnet/api/system.string). |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [CompareTo](M_Ranorex_Core_Descriptor_CompareTo.md) | Compares the current descriptor with another descriptor. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Equals(Object)](M_Ranorex_Core_Descriptor_Equals_1.md) | Determines whether the specified [Object](https://docs.microsoft.com/dotnet/api/system.object) is equal to this instance. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Equals(Descriptor)](M_Ranorex_Core_Descriptor_Equals.md) | Indicates whether the current object is equal to another object of the same type. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](M_Ranorex_Core_Descriptor_GetHashCode.md) | Returns a hash code for this instance. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ResolveWeight](M_Ranorex_Core_AttributeDescriptor_ResolveWeight.md) | Resolves the weight. |
| | [ToString](M_Ranorex_Core_Descriptor_ToString.md) | Creates a string representation. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |

 Top Events 
| | Name | Description |
|---|---|---|
| | [GlobalWeightResolving](E_Ranorex_Core_AttributeDescriptor_GlobalWeightResolving.md) | Occurs when the weight for any registered attribute needs to be resolved. Intended to be used by plugins to dynamically change weights based on context. |
| | [WeightResolving](E_Ranorex_Core_AttributeDescriptor_WeightResolving.md) | Occurs when the weight for this attribute needs to be resolved. Intended to be used by plugins to dynamically change weights based on context. |

 Top See Also 
#### Reference
 Ranorex.Core Namespace