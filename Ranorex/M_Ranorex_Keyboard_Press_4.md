# Keyboard.Press Method (Char, Duration, Boolean)

> **Summary:** Presses the key associated with the specified character and releases it again after the specified time.


| | KeyboardPress Method (Char, Duration, Boolean) |
|---|---|

 
> **Summary:** Presses the key associated with the specified character and releases it again after the specified time.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Press(
	char character,
	Duration keyPressTime,
	bool resetModifiers
)Public Shared Sub Press ( 
	character As Char,
	keyPressTime As Duration,
	resetModifiers As Boolean
)
```

 
#### Parameters
 character Type: System Char 
 A character associated with a key. keyPressTime Type: Ranorex Duration 
 The time between pressing and releasing the key. resetModifiers Type: System Boolean 
 True to reset the state of modifier keys (e.g. the ShiftKey ) to the original state before the call to this method. Remarks This method may cause modifier keys (like ControlKey or ShiftKey ) to be pressed or released. See Also 
#### Reference
 Keyboard Class Press Overload Ranorex Namespace