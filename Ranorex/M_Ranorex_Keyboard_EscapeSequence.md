# Keyboard.EscapeSequence Method

> **Summary:** Replaces escape characters in sequence by their escaped representation to be used with the Press(String) method.


| | KeyboardEscapeSequence Method |
|---|---|

 
> **Summary:** Replaces escape characters in sequence by their escaped representation to be used with the [Press(String)](M_Ranorex_Keyboard_Press_8.md) method.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static string EscapeSequence(
	string sequence
)Public Shared Function EscapeSequence ( 
	sequence As String
) As String
```

 
#### Parameters
 sequence Type: System String 
 An unescaped sequence of characters. 
#### Return Value
 Type: String 
 An escaped sequence of characters. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If sequence is a null reference. |

 See Also 
#### Reference
 Keyboard Class Ranorex Namespace