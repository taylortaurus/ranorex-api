# Keyboard.Press Method (Keys, Duration)

> **Summary:** Presses the specified key and releases it again after the specified time.


| | KeyboardPress Method (Keys, Duration) |
|---|---|

 
> **Summary:** Presses the specified key and releases it again after the specified time.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Press(
	Keys keyCode,
	Duration keyPressTime
)Public Shared Sub Press ( 
	keyCode As Keys,
	keyPressTime As Duration
)
```

 
#### Parameters
 keyCode Type: System.Windows.Forms Keys 
 The key. keyPressTime Type: Ranorex Duration 
 The time between pressing and releasing the key. Remarks This method does not consider modifier flags (like Control or Shift ) in the keyCode . See Also 
#### Reference
 Keyboard Class Press Overload Ranorex Namespace