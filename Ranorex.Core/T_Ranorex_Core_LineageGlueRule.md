# LineageGlueRule Class

> **Summary:** Represents a tree element creation rule.


| | LineageGlueRule Class |
|---|---|

 
> **Summary:** Represents a tree element creation rule.
 Inheritance Hierarchy System Object 
 Ranorex.Core Descriptor 
 Ranorex.Core LineageGlueRule 
 Ranorex.Plugin.CustomControls.PosListBox WinFormsPosLixBoxChildrenRule 
 Ranorex.Plugin.CustomControls.PosListBox WinFormsPosLixBoxRule 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[SerializableAttribute]
public abstract class LineageGlueRule : Descriptor<SerializableAttribute>
Public MustInherit Class LineageGlueRule
	Inherits Descriptor
```

 
The LineageGlueRule type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [LineageGlueRule(String, String, String, String, LineageGlueRule Action)](M_Ranorex_Core_LineageGlueRule__ctor.md) | Creates a new rule (with no before/after dependencies). |
| | [LineageGlueRule(String, String, String, String, LineageGlueRule Action, String , String )](M_Ranorex_Core_LineageGlueRule__ctor_1.md) | Creates a new rule. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [After](P_Ranorex_Core_LineageGlueRule_After.md) | A list of rule names which are required to be executed before this rule. |
| | [Before](P_Ranorex_Core_LineageGlueRule_Before.md) | A list of rule names which are required to be executed after this rule. |
| | [Description](P_Ranorex_Core_Descriptor_Description.md) | The description of instance the descriptor refers to. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [DisplayName](P_Ranorex_Core_Descriptor_DisplayName.md) | The name of the instance the descriptor refers to, with arbitrary casing. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [ExecutionAction](P_Ranorex_Core_LineageGlueRule_ExecutionAction.md) | Gets the action this glue rule performs on the source element and/or element bucket upon execution. |
| | [Name](P_Ranorex_Core_Descriptor_Name.md) | The name of the instance the descriptor refers to. This is enforced to be lower-case. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [OutputFlavor](P_Ranorex_Core_LineageGlueRule_OutputFlavor.md) | The name of the flavor to which the created elements belong to. |
| | [SourceFlavor](P_Ranorex_Core_LineageGlueRule_SourceFlavor.md) | The name of the flavor this rule applies to. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [CompareTo](M_Ranorex_Core_Descriptor_CompareTo.md) | Compares the current descriptor with another descriptor. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Equals(Object)](M_Ranorex_Core_Descriptor_Equals_1.md) | Determines whether the specified [Object](https://docs.microsoft.com/dotnet/api/system.object) is equal to this instance. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Equals(Descriptor)](M_Ranorex_Core_Descriptor_Equals.md) | Indicates whether the current object is equal to another object of the same type. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Execute](M_Ranorex_Core_LineageGlueRule_Execute.md) | Executes the rule. |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](M_Ranorex_Core_Descriptor_GetHashCode.md) | Returns a hash code for this instance. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](M_Ranorex_Core_Descriptor_ToString.md) | Creates a string representation. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |

 Top See Also 
#### Reference
 Ranorex.Core Namespace