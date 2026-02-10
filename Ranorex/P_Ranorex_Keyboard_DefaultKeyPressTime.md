# Keyboard.DefaultKeyPressTime Property

> **Summary:** Gets or sets the default time for a key press, i.e. the time elapsed between a key being pressed (KeyDown event) and released (KeyUp event) again.


| | KeyboardDefaultKeyPressTime Property |
|---|---|

 
> **Summary:** Gets or sets the default time for a key press, i.e. the time elapsed between a key being pressed ([KeyDown](E_Ranorex_Keyboard_KeyDown.md) event) and released ([KeyUp](E_Ranorex_Keyboard_KeyUp.md) event) again.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Duration DefaultKeyPressTime { get; set; }Public Shared Property DefaultKeyPressTime As Duration
	Get
	Set
```

 
#### Property Value
 Type: Duration Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | If the value is negative. |

 See Also 
#### Reference
 Keyboard Class Ranorex Namespace