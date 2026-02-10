# ReportLevel.ReportLevelConverter.ConvertFrom Method (ITypeDescriptorContext, CultureInfo, Object)

> **Summary:** Converts the given object to the type of this converter, using the specified context and culture information.


| | ReportLevelReportLevelConverterConvertFrom Method (ITypeDescriptorContext, CultureInfo, Object) |
|---|---|

 
> **Summary:** Converts the given object to the type of this converter, using the specified context and culture information.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic override Object ConvertFrom(
	ITypeDescriptorContext context,
	CultureInfo culture,
	Object value
)Public Overrides Function ConvertFrom ( 
	context As ITypeDescriptorContext,
	culture As CultureInfo,
	value As Object
) As Object
```

 
#### Parameters
 context Type: System.ComponentModel ITypeDescriptorContext 
 An ITypeDescriptorContext that provides a format context. culture Type: System.Globalization CultureInfo 
 The CultureInfo to use as the current culture. value Type: System Object 
 The Object to convert. 
#### Return Value
 Type: Object 
 An Object that represents the converted value. Exceptions 
| Exception | Condition |
|---|---|
| [NotSupportedException](https://docs.microsoft.com/dotnet/api/system.notsupportedexception) | The conversion cannot be performed. |

 See Also 
#### Reference
 ReportLevel ReportLevelConverter Class ConvertFrom Overload Ranorex Namespace