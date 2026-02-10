# Adapter.PressKeys Method (String, Duration)

> **Summary:** Tries to set focus to the adapter and then presses the keys specified by sequence.


| | AdapterPressKeys Method (String, Duration) |
|---|---|

 
> **Summary:** Tries to set focus to the adapter and then presses the keys specified by sequence .
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void PressKeys(
	string sequence,
	Duration keyPressTime
)Public Sub PressKeys ( 
	sequence As String,
	keyPressTime As Duration
)
```

 
#### Parameters
 sequence Type: System String 
 A sequence of characters and escape groups that specify the keys to press. keyPressTime Type: Ranorex Duration 
 The key press time. Remarks Each key is represented by a single character or an escape group. To specify a single keyboard character, use the character itself (e.g. use "aBc" to press the keys A, B+Shift, and C after another). Only the '{' character has a special meaning and needs to be escaped by preceding it with another '{' (specify "{{" to issue a '{' key press). 
Escape groups, signaled by braces "{}", may be used to produce a key action with any of the keys specified by the [Keys](https://docs.microsoft.com/dotnet/api/system.windows.forms.keys) enumeration. "{Z}" means that the 'z' key should be pressed, and "{return}" or "{enter}" that the Return key is to be pressed.
 
Additionally, in an escape group you can specify a modifier that determines whether the key should be hold down (e.g. {CONTROL down}), released (e.g. {shift up}), or pressed a number of times (e.g. {z 3}). In an escape group, key name and modifier must be separated by a single shift character.
 
The keys [A](https://docs.microsoft.com/dotnet/api/system.windows.forms.keys) to [Z](https://docs.microsoft.com/dotnet/api/system.windows.forms.keys) set the key modifiers (ALT, CTRL, SHIFT) and in particular the shift key depending on their case, even if used in an escape group. If these keys should not modify the shift key state, wrap them into an escape group and add "key" to the character, e.g. "{Rkey}" to press the R key without changing the shift key state.
 
When invoked on mobile elements, this method only supports the special keys {BACK} and {MENU}.
 See Also 
#### Reference
 Adapter Class PressKeys Overload Ranorex Namespace