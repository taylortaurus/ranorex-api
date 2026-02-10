# ReportLevel.ReportLevelConverter.ConvertTo Method (ITypeDescriptorContext, CultureInfo, Object, Type)

> **Summary:** Converts the given value object to the specified type, using the specified context and culture information.


| | ReportLevelReportLevelConverterConvertTo Method (ITypeDescriptorContext, CultureInfo, Object, Type) |
|---|---|

 
> **Summary:** Converts the given value object to the specified type, using the specified context and culture information.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic override Object ConvertTo(
	ITypeDescriptorContext context,
	CultureInfo culture,
	Object value,
	Type destinationType
)Public Overrides Function ConvertTo ( 
	context As ITypeDescriptorContext,
	culture As CultureInfo,
	value As Object,
	destinationType As Type
) As Object
```

 
#### Parameters
 context Type: System.ComponentModel ITypeDescriptorContext 
 An ITypeDescriptorContext that provides a format context. culture Type: System.Globalization CultureInfo 
 A CultureInfo . If null is passed, the current culture is assumed. value Type: System Object 
 The Object to convert. destinationType Type: System Type 
 The Type to convert the value parameter to. 
#### Return Value
 Type: Object 
 An Object that represents the converted value. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | The destinationType parameter is null. |
| [NotSupportedException](https://docs.microsoft.com/dotnet/api/system.notsupportedexception) | The conversion cannot be performed. |

 See Also 
#### Reference
 ReportLevel ReportLevelConverter Class ConvertTo Overload Ranorex Namespace