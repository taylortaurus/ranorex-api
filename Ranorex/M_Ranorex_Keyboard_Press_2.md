# Keyboard.Press Method (Char)

> **Summary:** Presses the key associated with the specified character and releases it again.


| | KeyboardPress Method (Char) |
|---|---|

 
> **Summary:** Presses the key associated with the specified character and releases it again.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Press(
	char character
)Public Shared Sub Press ( 
	character As Char
)
```

 
#### Parameters
 character Type: System Char 
 A character associated with a key. Remarks This method may cause modifier keys (like ControlKey or ShiftKey ) to be pressed or released. The original state of these modifier keys is restored by this method. See Also 
#### Reference
 Keyboard Class Press Overload Ranorex Namespace