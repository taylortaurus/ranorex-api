# ReportLevel Structure

> **Summary:** Defines (importance-) levels used for logging individual messages.


| | ReportLevel Structure |
|---|---|

 
> **Summary:** Defines (importance-) levels used for logging individual messages.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[SerializableAttribute]
[TypeConverterAttribute(typeof(ReportLevelReportLevelConverter))]
public struct ReportLevel : IComparable, 
	IComparable<ReportLevel>, IEquatable<ReportLevel>, IFormattable<SerializableAttribute>
<TypeConverterAttribute(GetType(ReportLevelReportLevelConverter))>
Public Structure ReportLevel
	Implements IComparable, IComparable(Of ReportLevel), 
	IEquatable(Of ReportLevel), IFormattable
```

 
The ReportLevel type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [ReportLevel](M_Ranorex_ReportLevel__ctor.md) | Constructs a new report level. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [CustomStyle](P_Ranorex_ReportLevel_CustomStyle.md) | Gets the custom CSS style of the report level. Is set to null if the default specified by the Ranorex stylesheet is to be used. |
| | [Level](P_Ranorex_ReportLevel_Level.md) | Gets the actual level value used to compare this instance to other instances. |
| | [Name](P_Ranorex_ReportLevel_Name.md) | Gets the name of this level. |
| | [StandardErrorValues](P_Ranorex_ReportLevel_StandardErrorValues.md) | Gets an array of the standard warning/error report levels. |
| | [StandardValues](P_Ranorex_ReportLevel_StandardValues.md) | Gets an array of the standard report levels. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [CompareTo(Object)](M_Ranorex_ReportLevel_CompareTo_1.md) | Compares the current instance with another object of the same type. |
| | [CompareTo(ReportLevel)](M_Ranorex_ReportLevel_CompareTo.md) | Compares the current instance with another report level. |
| | [Equals(Object)](M_Ranorex_ReportLevel_Equals_1.md) | Determines whether the specified [Object](https://docs.microsoft.com/dotnet/api/system.object) is equal to the current instance. (Overrides [ValueType Equals(Object)](https://docs.microsoft.com/dotnet/api/system.valuetype.equals#System_ValueType_Equals_System_Object_).) |
| | [Equals(ReportLevel)](M_Ranorex_ReportLevel_Equals.md) | Indicates whether the current object is equal to another object. |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](M_Ranorex_ReportLevel_GetHashCode.md) | Computes a hash for this instance. (Overrides [ValueType GetHashCode ](https://docs.microsoft.com/dotnet/api/system.valuetype.gethashcode#System_ValueType_GetHashCode).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [IsStandardValue](M_Ranorex_ReportLevel_IsStandardValue.md) | Determines whether the specified report level is a standard report level. |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Parse](M_Ranorex_ReportLevel_Parse.md) | Parses reportLevelString and returns a new ReportLevel instance. |
| | [ToString ](M_Ranorex_ReportLevel_ToString.md) | Returns a string represenation of this instance. (Overrides [ValueType ToString ](https://docs.microsoft.com/dotnet/api/system.valuetype.tostring#System_ValueType_ToString).) |
| | [ToString(IFormatProvider)](M_Ranorex_ReportLevel_ToString_1.md) | Returns a string represenation of this instance. |
| | [ToString(String)](M_Ranorex_ReportLevel_ToString_2.md) | Returns a string represenation of this instance. |
| | [ToString(String, IFormatProvider)](M_Ranorex_ReportLevel_ToString_3.md) | Returns a string represenation of this instance. |
| | [TryParse](M_Ranorex_ReportLevel_TryParse.md) | Tries parsing reportLevelString to a ReportLevel instance. |

 Top Operators 
| | Name | Description |
|---|---|---|
| | [Equality](M_Ranorex_ReportLevel_op_Equality.md) | Implements the operator ==. |
| | [GreaterThan](M_Ranorex_ReportLevel_op_GreaterThan.md) | Implements the operator >. |
| | [GreaterThanOrEqual](M_Ranorex_ReportLevel_op_GreaterThanOrEqual.md) | Implements the operator >=. |
| | [Inequality](M_Ranorex_ReportLevel_op_Inequality.md) | Implements the operator !=. |
| | [LessThan](M_Ranorex_ReportLevel_op_LessThan.md) | Implements the operator <. |
| | [LessThanOrEqual](M_Ranorex_ReportLevel_op_LessThanOrEqual.md) | Implements the operator <=. |

 Top Fields 
| | Name | Description |
|---|---|---|
| | [Always](F_Ranorex_ReportLevel_Always.md) | Indicates that report messages with this level will always be logged regardless of the level set to [MinimumReportLevel](P_Ranorex_Report_MinimumReportLevel.md). |
| | [Debug](F_Ranorex_ReportLevel_Debug.md) | Indicates a debug/trace message, typically used during development. |
| | [Error](F_Ranorex_ReportLevel_Error.md) | Indicates an error, usually of severe nature. |
| | [Failure](F_Ranorex_ReportLevel_Failure.md) | Indicates the failed execution of a test step. |
| | [Info](F_Ranorex_ReportLevel_Info.md) | Indicates a general informational message. |
| | [Inherit](F_Ranorex_ReportLevel_Inherit.md) | Indicates that the log level for a TestCaseNode should be inherited from its parent. Use this level only for setting the ReportLevel property. |
| | [None](F_Ranorex_ReportLevel_None.md) | **Obsolete. ** If set to [MinimumReportLevel](P_Ranorex_Report_MinimumReportLevel.md), indicates to log no report messages at all but such with report level [Always](F_Ranorex_ReportLevel_Always.md). |
| | [Success](F_Ranorex_ReportLevel_Success.md) | Indicates the successful execution of a test step. |
| | [Warn](F_Ranorex_ReportLevel_Warn.md) | Indicates a warning, e.g. an usual event or a recoverable error. |

 Top See Also 
#### Reference
 Ranorex Namespace