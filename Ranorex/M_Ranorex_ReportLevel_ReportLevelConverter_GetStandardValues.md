# ReportLevel.ReportLevelConverter.GetStandardValues Method (ITypeDescriptorContext)

> **Summary:** Returns a collection of standard values for the data type this type converter is designed for when provided with a format context.


| | ReportLevelReportLevelConverterGetStandardValues Method (ITypeDescriptorContext) |
|---|---|

 
> **Summary:** Returns a collection of standard values for the data type this type converter is designed for when provided with a format context.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic override TypeConverterStandardValuesCollection GetStandardValues(
	ITypeDescriptorContext context
)Public Overrides Function GetStandardValues ( 
	context As ITypeDescriptorContext
) As TypeConverterStandardValuesCollection
```

 
#### Parameters
 context Type: System.ComponentModel ITypeDescriptorContext 
 An ITypeDescriptorContext that provides a format context that can be used to extract additional information about the environment from which this converter is invoked. This parameter or properties of this parameter can be null. 
#### Return Value
 Type: TypeConverter StandardValuesCollection 
 A TypeConverter StandardValuesCollection that holds a standard set of valid values, or null if the data type does not support a standard set of values. See Also 
#### Reference
 ReportLevel ReportLevelConverter Class GetStandardValues Overload Ranorex Namespace