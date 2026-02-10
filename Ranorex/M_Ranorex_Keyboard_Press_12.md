# Keyboard.Press Method (Keys, Duration, Int32)

> **Summary:** Presses and releases the specified key for the specified number of times.


| | KeyboardPress Method (Keys, Duration, Int32) |
|---|---|

 
> **Summary:** Presses and releases the specified key for the specified number of times.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Press(
	Keys keyCode,
	Duration keyPressTime,
	int times
)Public Shared Sub Press ( 
	keyCode As Keys,
	keyPressTime As Duration,
	times As Integer
)
```

 
#### Parameters
 keyCode Type: System.Windows.Forms Keys 
 The key. keyPressTime Type: Ranorex Duration 
 The time between pressing and releasing the key. times Type: System Int32 
 The number of times to press the key. Remarks This method does not consider modifier flags (like Control or Shift ) in the keyCode . See Also 
#### Reference
 Keyboard Class Press Overload Ranorex Namespace