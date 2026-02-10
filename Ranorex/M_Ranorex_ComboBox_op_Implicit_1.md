# ComboBox Implicit Conversion (String to ComboBox)

> **Summary:** Implicitly converts a string to an instance of this class by searching the root.


| | ComboBox Conversion (String to ComboBox) |
|---|---|

 
> **Summary:** Implicitly converts a string to an instance of this class by searching the root.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static implicit operator ComboBox (
	string path
)Public Shared Widening Operator CType ( 
	path As String
) As ComboBox
```

 
#### Parameters
 path Type: System String 
 The search path. 
#### Return Value
 Type: ComboBox 
 The ComboBox. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If path is null . |
| [RxPathException](T_Ranorex_RxPathException.md) | If the specified path is not valid. |
| [ElementNotFoundException](T_Ranorex_ElementNotFoundException.md) | If no element is found. |
| [CapabilityNotSupportedException](T_Ranorex_CapabilityNotSupportedException.md) | If the element does not support the capabilities required by this adapter. |

 Remarks The DefaultSearchTimeout is used to search for the specified path. See Also 
#### Reference
 ComboBox Class Overload Ranorex Namespace