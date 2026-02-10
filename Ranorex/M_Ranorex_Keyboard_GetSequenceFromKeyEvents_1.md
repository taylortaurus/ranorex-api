# Keyboard.GetSequenceFromKeyEvents Method (IList(KeyValuePair(KeyEventArgs, Boolean)), Int32)

> **Summary:** Gets a string that can be passed to Press(String) from a list of key events.


| | KeyboardGetSequenceFromKeyEvents Method (IListKeyValuePairKeyEventArgs, Boolean, Int32) |
|---|---|

 
> **Summary:** Gets a string that can be passed to [Press(String)](M_Ranorex_Keyboard_Press_8.md) from a list of key events.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static string GetSequenceFromKeyEvents(
	IList<KeyValuePair<KeyEventArgs, bool>> keyEvents,
	int upDownEventRearrangeMaxDistance
)Public Shared Function GetSequenceFromKeyEvents ( 
	keyEvents As IList(Of KeyValuePair(Of KeyEventArgs, Boolean)),
	upDownEventRearrangeMaxDistance As Integer
) As String
```

 
#### Parameters
 keyEvents Type: System.Collections.Generic IList KeyValuePair KeyEventArgs , Boolean 
 A list of key events. Each key event is a pair of KeyEventArgs and a Boolean that specifies whether the key was pressed ( true ) or released ( false ). upDownEventRearrangeMaxDistance Type: System Int32 
 The maximum distance between up and down events of a single key to be merged into a key press. 
#### Return Value
 Type: String 
 The key sequence represented as a string. See Also 
#### Reference
 Keyboard Class GetSequenceFromKeyEvents Overload Ranorex Namespace