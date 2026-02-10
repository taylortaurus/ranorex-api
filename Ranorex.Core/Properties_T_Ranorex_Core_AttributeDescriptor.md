# AttributeDescriptor Properties

> **Summary:** Gets the capability containing this attribute.


| | AttributeDescriptor Properties |
|---|---|

 
The [AttributeDescriptor](T_Ranorex_Core_AttributeDescriptor.md) type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [Container](P_Ranorex_Core_AttributeDescriptor_Container.md) | Gets the capability containing this attribute. |
| | [Description](P_Ranorex_Core_Descriptor_Description.md) | The description of instance the descriptor refers to. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [DisplayName](P_Ranorex_Core_Descriptor_DisplayName.md) | The name of the instance the descriptor refers to, with arbitrary casing. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Name](P_Ranorex_Core_Descriptor_Name.md) | The name of the instance the descriptor refers to. This is enforced to be lower-case. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [ReadOnly](P_Ranorex_Core_AttributeDescriptor_ReadOnly.md) | Gets a value specifying if the attribute value is read-only. |
| | [TruncationLength](P_Ranorex_Core_AttributeDescriptor_TruncationLength.md) | Gets or sets the maximum length of the string representation of an attribute value when used in RxPaths. If the length of the string representation of the attribute value is greater than this value, the string representation is truncated at the next word boundary (extending truncation length up to 100% of the configured value) and converted to a StartsWith expression. |
| | [ValueType](P_Ranorex_Core_AttributeDescriptor_ValueType.md) | The type of the attribute value. The type should provide a useful ToString() implementation, and additionally, a useful explicit cast from [String](https://docs.microsoft.com/dotnet/api/system.string). |

 Top See Also 
#### Reference
 AttributeDescriptor Class Ranorex.Core Namespace