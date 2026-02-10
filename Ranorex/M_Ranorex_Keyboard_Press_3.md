# Keyboard.Press Method (Char, Duration)

> **Summary:** Presses the key associated with the specified character and releases it again after the specified time.


| | KeyboardPress Method (Char, Duration) |
|---|---|

 
> **Summary:** Presses the key associated with the specified character and releases it again after the specified time.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Press(
	char character,
	Duration keyPressTime
)Public Shared Sub Press ( 
	character As Char,
	keyPressTime As Duration
)
```

 
#### Parameters
 character Type: System Char 
 A character associated with a key. keyPressTime Type: Ranorex Duration 
 The time between pressing and releasing the key. Remarks This method may cause modifier keys (like ControlKey or ShiftKey ) to be pressed or released. The original state of these modifier keys is restored by this method. See Also 
#### Reference
 Keyboard Class Press Overload Ranorex Namespace