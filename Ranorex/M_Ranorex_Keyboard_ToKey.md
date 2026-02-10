# Keyboard.ToKey Method

> **Summary:** Converts the specified string representation (see ToString(Keys)) to a Keys value.


| | KeyboardToKey Method |
|---|---|

 
> **Summary:** Converts the specified string representation (see [ToString(Keys)](M_Ranorex_Keyboard_ToString.md)) to a [Keys](https://docs.microsoft.com/dotnet/api/system.windows.forms.keys) value.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Keys ToKey(
	string key
)Public Shared Function ToKey ( 
	key As String
) As Keys
```

 
#### Parameters
 key Type: System String 
 The string representation of a key. 
#### Return Value
 Type: Keys 
 The key value. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the string representation of the key is invalid. |

 See Also 
#### Reference
 Keyboard Class Ranorex Namespace