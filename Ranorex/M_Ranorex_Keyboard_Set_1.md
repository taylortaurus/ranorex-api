# Keyboard.Set Method (Char, Boolean, Boolean)

> **Summary:** Sets the state of the key associated with the specified character to either pressed/down or released/up.


| | KeyboardSet Method (Char, Boolean, Boolean) |
|---|---|

 
> **Summary:** Sets the state of the key associated with the specified character to either pressed/down or released/up.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Set(
	char character,
	bool down,
	bool resetModifiers
)Public Shared Sub Set ( 
	character As Char,
	down As Boolean,
	resetModifiers As Boolean
)
```

 
#### Parameters
 character Type: System Char 
 A character associated with a key. down Type: System Boolean 
 True to press the key, false to release it. resetModifiers Type: System Boolean 
 True to reset the state of modifier keys (e.g. the ShiftKey ) to the original state before the call to this method. Remarks This method may cause modifier keys (like ControlKey or ShiftKey ) to be pressed or released. See Also 
#### Reference
 Keyboard Class Set Overload Ranorex Namespace