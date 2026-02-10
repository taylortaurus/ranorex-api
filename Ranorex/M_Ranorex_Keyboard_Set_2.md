# Keyboard.Set Method (Keys, Boolean)

> **Summary:** Sets the state of the specified key to either pressed/down or released/up.


| | KeyboardSet Method (Keys, Boolean) |
|---|---|

 
> **Summary:** Sets the state of the specified key to either pressed/down or released/up.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Set(
	Keys keyCode,
	bool down
)Public Shared Sub Set ( 
	keyCode As Keys,
	down As Boolean
)
```

 
#### Parameters
 keyCode Type: System.Windows.Forms Keys 
 The key. down Type: System Boolean 
 True to press the key, false to release it. Remarks This method does not consider modifier flags (like Control or Shift ) in the keyCode . See Also 
#### Reference
 Keyboard Class Set Overload Ranorex Namespace