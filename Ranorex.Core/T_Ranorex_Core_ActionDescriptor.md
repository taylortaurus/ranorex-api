# ActionDescriptor Class

> **Summary:** A descriptor for actions which are essentially methods.


| | ActionDescriptor Class |
|---|---|

 
> **Summary:** A descriptor for actions which are essentially methods.
 Inheritance Hierarchy System Object 
 Ranorex.Core Descriptor 
 Ranorex.Core ActionDescriptor 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[SerializableAttribute]
public class ActionDescriptor : Descriptor<SerializableAttribute>
Public Class ActionDescriptor
	Inherits Descriptor
```

 
The ActionDescriptor type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [ActionDescriptor](M_Ranorex_Core_ActionDescriptor__ctor.md) | Creates a new action descriptor. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Arguments](P_Ranorex_Core_ActionDescriptor_Arguments.md) | Gets a list of key-value pairs describing the arguments of the action. |
| | [Description](P_Ranorex_Core_Descriptor_Description.md) | The description of instance the descriptor refers to. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [DisplayName](P_Ranorex_Core_Descriptor_DisplayName.md) | The name of the instance the descriptor refers to, with arbitrary casing. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Name](P_Ranorex_Core_Descriptor_Name.md) | The name of the instance the descriptor refers to. This is enforced to be lower-case. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [ProvideErrorMessage](P_Ranorex_Core_ActionDescriptor_ProvideErrorMessage.md) | Provides a custom representation of an error. |
| | [Returns](P_Ranorex_Core_ActionDescriptor_Returns.md) | Gets the return value of this action. If this action does not return a value, the value is null . |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [CompareTo](M_Ranorex_Core_ActionDescriptor_CompareTo.md) | Compares the current descriptor with another descriptor. (Overrides [Descriptor CompareTo(Descriptor)](M_Ranorex_Core_Descriptor_CompareTo.md).) |
| | [Equals(Object)](M_Ranorex_Core_Descriptor_Equals_1.md) | Determines whether the specified [Object](https://docs.microsoft.com/dotnet/api/system.object) is equal to this instance. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Equals(Descriptor)](M_Ranorex_Core_Descriptor_Equals.md) | Indicates whether the current object is equal to another object of the same type. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](M_Ranorex_Core_Descriptor_GetHashCode.md) | Returns a hash code for this instance. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](M_Ranorex_Core_Descriptor_ToString.md) | Creates a string representation. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |

 Top See Also 
#### Reference
 Ranorex.Core Namespace