# Keyboard.Up Method (Keys, Int32, Boolean)

> **Summary:** Sets the state of the specified key to released/up.


| | KeyboardUp Method (Keys, Int32, Boolean) |
|---|---|

 
> **Summary:** Sets the state of the specified key to released/up.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Up(
	Keys key,
	int scanCode,
	bool setModifiers
)Public Shared Sub Up ( 
	key As Keys,
	scanCode As Integer,
	setModifiers As Boolean
)
```

 
#### Parameters
 key Type: System.Windows.Forms Keys 
 The key. scanCode Type: System Int32 
 The hardware scan code for the key. Specify DefaultScanCode to use the default scan code for the specified virtual key . setModifiers Type: System Boolean 
 A value specifying whether to set the modifiers specified in the key . See Also 
#### Reference
 Keyboard Class Up Overload Ranorex Namespace