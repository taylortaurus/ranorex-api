# Keyboard.Set Method (Keys, Int32, Boolean, Boolean)

> **Summary:** Sets the state of the specified key to either pressed/down or released/up.


| | KeyboardSet Method (Keys, Int32, Boolean, Boolean) |
|---|---|

 
> **Summary:** Sets the state of the specified key to either pressed/down or released/up.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Set(
	Keys key,
	int scanCode,
	bool down,
	bool setModifiers
)Public Shared Sub Set ( 
	key As Keys,
	scanCode As Integer,
	down As Boolean,
	setModifiers As Boolean
)
```

 
#### Parameters
 key Type: System.Windows.Forms Keys 
 The key. scanCode Type: System Int32 
 The hardware scan code for the key. Specify DefaultScanCode to use the default scan code for the specified virtual key . down Type: System Boolean 
 True to press the key, false to release it. setModifiers Type: System Boolean 
 A value specifying whether to set the modifiers specified in the key . See Also 
#### Reference
 Keyboard Class Set Overload Ranorex Namespace