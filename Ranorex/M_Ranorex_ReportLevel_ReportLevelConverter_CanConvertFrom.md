# ReportLevel.ReportLevelConverter.CanConvertFrom Method (ITypeDescriptorContext, Type)

> **Summary:** Returns whether this converter can convert an object of the given type to the type of this converter, using the specified context.


| | ReportLevelReportLevelConverterCanConvertFrom Method (ITypeDescriptorContext, Type) |
|---|---|

 
> **Summary:** Returns whether this converter can convert an object of the given type to the type of this converter, using the specified context.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic override bool CanConvertFrom(
	ITypeDescriptorContext context,
	Type sourceType
)Public Overrides Function CanConvertFrom ( 
	context As ITypeDescriptorContext,
	sourceType As Type
) As Boolean
```

 
#### Parameters
 context Type: System.ComponentModel ITypeDescriptorContext 
 An ITypeDescriptorContext that provides a format context. sourceType Type: System Type 
 A Type that represents the type you want to convert from. 
#### Return Value
 Type: Boolean 
 true if this converter can perform the conversion; otherwise, false. See Also 
#### Reference
 ReportLevel ReportLevelConverter Class CanConvertFrom Overload Ranorex Namespace