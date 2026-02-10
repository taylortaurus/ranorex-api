# Keyboard.Down Method (Char, Boolean)

> **Summary:** Sets the state of the key associated with the specified character to pressed/down.


| | KeyboardDown Method (Char, Boolean) |
|---|---|

 
> **Summary:** Sets the state of the key associated with the specified character to pressed/down.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Down(
	char character,
	bool resetModifiers
)Public Shared Sub Down ( 
	character As Char,
	resetModifiers As Boolean
)
```

 
#### Parameters
 character Type: System Char 
 A character associated with a key. resetModifiers Type: System Boolean 
 True to reset the state of modifier keys (e.g. the ShiftKey ) to the original state before the call to this method. Remarks This method may cause modifier keys (like ControlKey or ShiftKey ) to be pressed or released. See Also 
#### Reference
 Keyboard Class Down Overload Ranorex Namespace