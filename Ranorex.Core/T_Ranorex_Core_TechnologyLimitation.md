# TechnologyLimitation Class

> **Summary:** Describes a limitation that a technology has encountered.


| | TechnologyLimitation Class |
|---|---|

 
> **Summary:** Describes a limitation that a technology has encountered.
 Inheritance Hierarchy System Object 
 Ranorex.Core TechnologyLimitation 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[SerializableAttribute]
[TypeConverterAttribute(typeof(ExpandableObjectConverter))]
public sealed class TechnologyLimitation<SerializableAttribute>
<TypeConverterAttribute(GetType(ExpandableObjectConverter))>
Public NotInheritable Class TechnologyLimitation
```

 
The TechnologyLimitation type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [TechnologyLimitation(String, String, String, String)](M_Ranorex_Core_TechnologyLimitation__ctor.md) | **Obsolete. ** Creates a new instance. |
| | [TechnologyLimitation(String, String, String, String, TechnologyLimitation LogToReportOption)](M_Ranorex_Core_TechnologyLimitation__ctor_1.md) | **Obsolete. ** Creates a new instance. |
| | [TechnologyLimitation(String, String, String, String, IDictionary String, String , String, TechnologyLimitation LogToReportOption)](M_Ranorex_Core_TechnologyLimitation__ctor_2.md) | **Obsolete. ** Creates a new instance. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [HelpUrl](P_Ranorex_Core_TechnologyLimitation_HelpUrl.md) | **Obsolete. ** Gets the relative URL to the corresponding help topic in the Ranorex User Guide. |
| | [HelpUrlAbsolute](P_Ranorex_Core_TechnologyLimitation_HelpUrlAbsolute.md) | **Obsolete. ** Gets the absolute URL to the corresponding help topic in the Ranorex User Guide. |
| | [LogToReport](P_Ranorex_Core_TechnologyLimitation_LogToReport.md) | Gets a value indicating whether this technology limitation should be logged to the [Report](../Ranorex/T_Ranorex_Report.md). |
| | [Message](P_Ranorex_Core_TechnologyLimitation_Message.md) | Gets a message describing the limitation. |
| | [Name](P_Ranorex_Core_TechnologyLimitation_Name.md) | Gets the unique identifier for the limitation. |
| | [Technology](P_Ranorex_Core_TechnologyLimitation_Technology.md) | Gets the technology that encountered the limitation. |
| | [WizardPageName](P_Ranorex_Core_TechnologyLimitation_WizardPageName.md) | Gets the name of the wizard page to use. |
| | [WizardProperties](P_Ranorex_Core_TechnologyLimitation_WizardProperties.md) | Gets the wizard properties. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Build](M_Ranorex_Core_TechnologyLimitation_Build.md) | Creates a new builder instance with all mandatory fields. |
| | [Equals](M_Ranorex_Core_TechnologyLimitation_Equals.md) | Returns whether this instance is equal to obj . (Overrides [Object Equals(Object)](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetFirstNonIgnoredLimitation](M_Ranorex_Core_TechnologyLimitation_GetFirstNonIgnoredLimitation.md) | Gets the first non-ignored limitation that applies to element or to one of its ancestors. |
| | [GetHashCode](M_Ranorex_Core_TechnologyLimitation_GetHashCode.md) | Gets a hash code for this instance. (Overrides [Object GetHashCode ](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core Namespace