# Distance.DistanceConverter.CanConvertFrom Method (ITypeDescriptorContext, Type)

> **Summary:** Return true for String type.


| | DistanceDistanceConverterCanConvertFrom Method (ITypeDescriptorContext, Type) |
|---|---|

 
> **Summary:** Return true for [String](https://docs.microsoft.com/dotnet/api/system.string) type.
 Namespace: Ranorex.Core 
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
 true if this converter can perform the conversion; otherwise, false . See Also 
#### Reference
 Distance DistanceConverter Class CanConvertFrom Overload Ranorex.Core Namespace