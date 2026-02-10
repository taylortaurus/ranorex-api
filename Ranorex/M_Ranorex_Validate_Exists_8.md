# Validate.Exists Method (RxPath)

> **Summary:** Validates if the element for the specified path exists using the DefaultSearchTimeout to keep looking for an element matching the path.


| | ValidateExists Method (RxPath) |
|---|---|

 
> **Summary:** Validates if the element for the specified path exists using the [DefaultSearchTimeout](P_Ranorex_Adapter_DefaultSearchTimeout.md) to keep looking for an element matching the path.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Exists(
	RxPath path
)Public Shared Sub Exists ( 
	path As RxPath
)
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The path to validate. Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails. |

 See Also 
#### Reference
 Validate Class Exists Overload Ranorex Namespace