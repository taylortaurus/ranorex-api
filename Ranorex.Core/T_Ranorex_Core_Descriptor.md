# Descriptor Class

> **Summary:** The base descriptor used by many classes in the core.


| | Descriptor Class |
|---|---|

 
> **Summary:** The base descriptor used by many classes in the core.
 Inheritance Hierarchy System Object 
 Ranorex.Core Descriptor 
 More... Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[SerializableAttribute]
[TypeConverterAttribute(typeof(ExpandableObjectConverter))]
public class Descriptor : IEquatable<Descriptor>, 
	IComparable<Descriptor><SerializableAttribute>
<TypeConverterAttribute(GetType(ExpandableObjectConverter))>
Public Class Descriptor
	Implements IEquatable(Of Descriptor), IComparable(Of Descriptor)
```

 
The Descriptor type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [Descriptor](M_Ranorex_Core_Descriptor__ctor.md) | Creates a new descriptor. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Description](P_Ranorex_Core_Descriptor_Description.md) | The description of instance the descriptor refers to. |
| | [DisplayName](P_Ranorex_Core_Descriptor_DisplayName.md) | The name of the instance the descriptor refers to, with arbitrary casing. |
| | [Name](P_Ranorex_Core_Descriptor_Name.md) | The name of the instance the descriptor refers to. This is enforced to be lower-case. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [CompareTo](M_Ranorex_Core_Descriptor_CompareTo.md) | Compares the current descriptor with another descriptor. |
| | [CreateCaseInsensitiveIdentifier](M_Ranorex_Core_Descriptor_CreateCaseInsensitiveIdentifier.md) | Creates a case insensitive identifier out of a display name. |
| | [Equals(Object)](M_Ranorex_Core_Descriptor_Equals_1.md) | Determines whether the specified [Object](https://docs.microsoft.com/dotnet/api/system.object) is equal to this instance. (Overrides [Object Equals(Object)](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_).) |
| | [Equals(Descriptor)](M_Ranorex_Core_Descriptor_Equals.md) | Indicates whether the current object is equal to another object of the same type. |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](M_Ranorex_Core_Descriptor_GetHashCode.md) | Returns a hash code for this instance. (Overrides [Object GetHashCode ](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](M_Ranorex_Core_Descriptor_ToString.md) | Creates a string representation. (Overrides [Object ToString ](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString).) |

 Top Operators 
| | Name | Description |
|---|---|---|
| | [Equality](M_Ranorex_Core_Descriptor_op_Equality.md) | Implements the operator ==. |
| | [Inequality](M_Ranorex_Core_Descriptor_op_Inequality.md) | Implements the operator !=. |

 Top See Also 
#### Reference
 Ranorex.Core Namespace Inheritance Hierarchy System Object 
 Ranorex.Core Descriptor 
 Ranorex.Core ActionDescriptor 
 Ranorex.Core ActionDescriptor Argument 
 Ranorex.Core AttributeDescriptor 
 Ranorex.Core Capability 
 Ranorex.Core LineageGlueRule 
 Ranorex.Core Plugin 
