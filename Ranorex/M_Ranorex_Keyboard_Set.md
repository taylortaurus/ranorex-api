# Keyboard.Set Method (Char, Boolean)

> **Summary:** Sets the state of the key associated with the specified character to either pressed/down or released/up.


| | KeyboardSet Method (Char, Boolean) |
|---|---|

 
> **Summary:** Sets the state of the key associated with the specified character to either pressed/down or released/up.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Set(
	char character,
	bool down
)Public Shared Sub Set ( 
	character As Char,
	down As Boolean
)
```

 
#### Parameters
 character Type: System Char 
 A character associated with a key. down Type: System Boolean 
 True to press the key, false to release it. Remarks This method may cause modifier keys (like ControlKey or ShiftKey ) to be pressed or released. The original state of these modifier keys is restored by this method. See Also 
#### Reference
 Keyboard Class Set Overload Ranorex Namespace