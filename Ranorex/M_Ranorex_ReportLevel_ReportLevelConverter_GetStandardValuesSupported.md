# ReportLevel.ReportLevelConverter.GetStandardValuesSupported Method (ITypeDescriptorContext)

> **Summary:** Returns whether this object supports a standard set of values that can be picked from a list, using the specified context.


| | ReportLevelReportLevelConverterGetStandardValuesSupported Method (ITypeDescriptorContext) |
|---|---|

 
> **Summary:** Returns whether this object supports a standard set of values that can be picked from a list, using the specified context.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic override bool GetStandardValuesSupported(
	ITypeDescriptorContext context
)Public Overrides Function GetStandardValuesSupported ( 
	context As ITypeDescriptorContext
) As Boolean
```

 
#### Parameters
 context Type: System.ComponentModel ITypeDescriptorContext 
 An ITypeDescriptorContext that provides a format context. 
#### Return Value
 Type: Boolean 
 true if GetStandardValues should be called to find a common set of values the object supports; otherwise, false. See Also 
#### Reference
 ReportLevel ReportLevelConverter Class GetStandardValuesSupported Overload Ranorex Namespace