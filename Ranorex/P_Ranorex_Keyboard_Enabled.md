# Keyboard.Enabled Property

> **Summary:** Gets or sets a value indicating whether physical keyboard actions are enabled.


| | KeyboardEnabled Property |
|---|---|

 
> **Summary:** Gets or sets a value indicating whether physical keyboard actions are enabled.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool Enabled { get; set; }Public Shared Property Enabled As Boolean
	Get
	Set
```

 
#### Property Value
 Type: Boolean Remarks If the keyboard is disabled, physical keyboard actions will be ignored, i.e. they are not passed on to the system. However, the Keyboard events (like KeyDown ) will still be raised with the SuppressKeyPress property of the event arguments set to true . To re-enable specific keyboard events, set the SuppressKeyPress of the event arguments to false . See Also 
#### Reference
 Keyboard Class Ranorex Namespace