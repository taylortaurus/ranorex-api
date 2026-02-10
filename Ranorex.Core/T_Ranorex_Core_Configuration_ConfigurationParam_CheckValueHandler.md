# Configuration.ConfigurationParam.CheckValueHandler Delegate

> **Summary:** Checks whether the value is valid for this parameter and converts the value to a valid format if possible.


| | ConfigurationConfigurationParamCheckValueHandler Delegate |
|---|---|

 
> **Summary:** Checks whether the value is valid for this parameter and converts the value to a valid format if possible.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic delegate Object CheckValueHandler(
	Object value
)Public Delegate Function CheckValueHandler ( 
	value As Object
) As Object
```

 
#### Parameters
 value Type: System Object 
 The value to set to the Value property. 
#### Return Value
 Type: Object 
 The checked value, possibly converted to a valid format if possible. Remarks Throw an ArgumentException inside the handler if the value is not a valid value and cannot be made valid for this parameter. See Also 
#### Reference
 Ranorex.Core Namespace