# NullableBoolTypeConverter.ConvertTo Method (ITypeDescriptorContext, CultureInfo, Object, Type)

> **Summary:** Converts a nullable Boolean to a String.


| | NullableBoolTypeConverterConvertTo Method (ITypeDescriptorContext, CultureInfo, Object, Type) |
|---|---|

 
> **Summary:** Converts a nullable [Boolean](https://docs.microsoft.com/dotnet/api/system.boolean) to a [String](https://docs.microsoft.com/dotnet/api/system.string).
 Namespace: Ranorex.Core 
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
 The CultureInfo to use as the current culture. value Type: System Object 
 The Object to convert. destinationType Type: System Type 
 The Type to convert the value parameter to. 
#### Return Value
 Type: Object 
 A String representation of the nullable Boolean if destinationType is type String ; otherwise the value returned by the base method. See Also 
#### Reference
 NullableBoolTypeConverter Class ConvertTo Overload Ranorex.Core Namespace