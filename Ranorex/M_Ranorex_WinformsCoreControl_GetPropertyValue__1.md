# WinformsCoreControl.GetPropertyValue(T) Method (BindingFlags, String)

> **Summary:** Gets the (serializable) value of the specified control property.


| | WinformsCoreControlGetPropertyValueT Method (BindingFlags, String) |
|---|---|

 
> **Summary:** Gets the (serializable) value of the specified control property.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.WinForms.Core (in Ranorex.Plugin.WinForms.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic T GetPropertyValue<T>(
	BindingFlags flags,
	string name
)
Public Function GetPropertyValue(Of T) ( 
	flags As BindingFlags,
	name As String
) As T
```

 
#### Parameters
 flags Type: System.Reflection BindingFlags 
 A combination of flags that further specify which property to get. name Type: System String 
 The name of the property. 
#### Type Parameters
 T The type of the property to get the value from. 
#### Return Value
 Type: T 
 The value of the named property or the default value of the specified type if the returned value is null and the specified type is a value type. Exceptions 
| Exception | Condition |
|---|---|
| [InvalidCastException](https://docs.microsoft.com/dotnet/api/system.invalidcastexception) | If the returned value cannot be casted to the specified type. |
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 WinformsCoreControl Class GetPropertyValue Overload Ranorex Namespace