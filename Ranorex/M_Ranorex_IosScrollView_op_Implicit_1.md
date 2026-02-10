# IosScrollView Implicit Conversion (String to IosScrollView)

> **Summary:** Implicitly converts a string to an instance of this class by searching the root.


| | IosScrollView Conversion (String to IosScrollView) |
|---|---|

 
> **Summary:** Implicitly converts a string to an instance of this class by searching the root.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Mobile (in Ranorex.Plugin.Mobile.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static implicit operator IosScrollView (
	string path
)Public Shared Widening Operator CType ( 
	path As String
) As IosScrollView
```

 
#### Parameters
 path Type: System String 
 The search path. 
#### Return Value
 Type: IosScrollView 
 The IosScrollView. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If path is null . |
| [RxPathException](T_Ranorex_RxPathException.md) | If the specified path is not valid. |
| [ElementNotFoundException](T_Ranorex_ElementNotFoundException.md) | If no element is found. |
| [CapabilityNotSupportedException](T_Ranorex_CapabilityNotSupportedException.md) | If the element does not support the capabilities required by this adapter. |

 Remarks The DefaultSearchTimeout is used to search for the specified path. See Also 
#### Reference
 IosScrollView Class Overload Ranorex Namespace