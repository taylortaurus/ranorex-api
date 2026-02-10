# Keyboard.Press Method (Keys, Int32, Duration, Int32, Boolean)

> **Summary:** Presses and releases the specified key for the specified number of times.


| | KeyboardPress Method (Keys, Int32, Duration, Int32, Boolean) |
|---|---|

 
> **Summary:** Presses and releases the specified key for the specified number of times.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Press(
	Keys key,
	int scanCode,
	Duration keyPressTime,
	int times,
	bool setModifiers
)Public Shared Sub Press ( 
	key As Keys,
	scanCode As Integer,
	keyPressTime As Duration,
	times As Integer,
	setModifiers As Boolean
)
```

 
#### Parameters
 key Type: System.Windows.Forms Keys 
 The key. scanCode Type: System Int32 
 The hardware scan code for the key. Specify DefaultScanCode to use the default scan code for the specified virtual key . keyPressTime Type: Ranorex Duration 
 The time between pressing and releasing the key. times Type: System Int32 
 The number of times to press the key. setModifiers Type: System Boolean 
 A value specifying whether to set the modifiers specified in the key . See Also 
#### Reference
 Keyboard Class Press Overload Ranorex Namespace