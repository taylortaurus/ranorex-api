# ReportLevel.ToString Method (String, IFormatProvider)

> **Summary:** Returns a string represenation of this instance.


| | ReportLevelToString Method (String, IFormatProvider) |
|---|---|

 
> **Summary:** Returns a string represenation of this instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic string ToString(
	string format,
	IFormatProvider formatProvider
)Public Function ToString ( 
	format As String,
	formatProvider As IFormatProvider
) As String
```

 
#### Parameters
 format Type: System String 
 The String specifying the format to use or null to use the default format. formatProvider Type: System IFormatProvider 
 The IFormatProvider to use or null to obtain the format information from the current locale setting of the operating system. 
#### Return Value
 Type: String 
 A string representation of this instance. 
#### Implements
 IFormattable ToString(String, IFormatProvider) 
 Remarks The following string values are valid for format : 
| Format String | Description and Associated Properties |
|---|---|
| g | General format. Returns the [Name](P_Ranorex_ReportLevel_Name.md) of the report level. |
| h | Human readable format. "g" format is used if this instance is one of the [StandardValues](P_Ranorex_ReportLevel_StandardValues.md); otherwise "r" format is used. |
| r | Round-trip (serialization) format. Returns a string representation containing all the information to create the instance again using the [Parse(String)](M_Ranorex_ReportLevel_Parse.md) method. |
| d | Decimal format. Returns the [Level](P_Ranorex_ReportLevel_Level.md) in decimal form. See [ToString(String, IFormatProvider)](https://docs.microsoft.com/dotnet/api/system.int32.tostring#System_Int32_ToString_System_String_System_IFormatProvider_) for more info. |
| x | Hexadecimal format. Returns the [Level](P_Ranorex_ReportLevel_Level.md) in hexadecimal form. See [ToString(String, IFormatProvider)](https://docs.microsoft.com/dotnet/api/system.int32.tostring#System_Int32_ToString_System_String_System_IFormatProvider_) for more info. |

 See Also 
#### Reference
 ReportLevel Structure ToString Overload Ranorex Namespace