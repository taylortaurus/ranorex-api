# Keyboard.Press Method (Char, Duration, Int32)

> **Summary:** Presses and releases the key associated with the specified character for the specified number of times.


| | KeyboardPress Method (Char, Duration, Int32) |
|---|---|

 
> **Summary:** Presses and releases the key associated with the specified character for the specified number of times.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Press(
	char character,
	Duration keyPressTime,
	int times
)Public Shared Sub Press ( 
	character As Char,
	keyPressTime As Duration,
	times As Integer
)
```

 
#### Parameters
 character Type: System Char 
 A character associated with a key. keyPressTime Type: Ranorex Duration 
 The time between pressing and releasing the key. times Type: System Int32 
 The number of times to press the key. Remarks This method may cause modifier keys (like ControlKey or ShiftKey ) to be pressed or released. The original state of these modifier keys is restored by this method. See Also 
#### Reference
 Keyboard Class Press Overload Ranorex Namespace