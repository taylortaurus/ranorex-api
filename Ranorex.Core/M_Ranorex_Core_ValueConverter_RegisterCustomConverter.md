# ValueConverter.RegisterCustomConverter Method

> **Summary:** Registers a custom value converter to use with FromString() and ToString()


| | ValueConverterRegisterCustomConverter Method |
|---|---|

 
> **Summary:** Registers a custom value converter to use with FromString() and ToString()
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void RegisterCustomConverter(
	Type type,
	ValueFromStringDelegate fromConv,
	ValueToStringDelegate toConv
)Public Shared Sub RegisterCustomConverter ( 
	type As Type,
	fromConv As ValueFromStringDelegate,
	toConv As ValueToStringDelegate
)
```

 
#### Parameters
 type Type: System Type 
 The type to register the converter for. fromConv Type: Ranorex.Core ValueFromStringDelegate 
 The converter delegate for "FromString". toConv Type: Ranorex.Core ValueToStringDelegate 
 The converter delegate for "ToString". See Also 
#### Reference
 ValueConverter Class Ranorex.Core Namespace