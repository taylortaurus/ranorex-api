# Duration.DurationConverter.ConvertFrom Method (ITypeDescriptorContext, CultureInfo, Object)

> **Summary:** Creates a Duration instance from a String.


| | DurationDurationConverterConvertFrom Method (ITypeDescriptorContext, CultureInfo, Object) |
|---|---|

 
> **Summary:** Creates a [Duration](T_Ranorex_Duration.md) instance from a [String](https://docs.microsoft.com/dotnet/api/system.string).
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
 A Duration that represents the converted value. Exceptions 
| Exception | Condition |
|---|---|
| [NotSupportedException](https://docs.microsoft.com/dotnet/api/system.notsupportedexception) | The conversion cannot be performed. |

 See Also 
#### Reference
 Duration DurationConverter Class ConvertFrom Overload Ranorex Namespace