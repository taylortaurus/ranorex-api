# Mouse.Enabled Property

> **Summary:** Gets or sets a value indicating whether physical mouse actions are enabled.


| | MouseEnabled Property |
|---|---|

 
> **Summary:** Gets or sets a value indicating whether physical mouse actions are enabled.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool Enabled { get; set; }Public Shared Property Enabled As Boolean
	Get
	Set
```

 
#### Property Value
 Type: Boolean Remarks If the mouse is disabled, physical mouse movements will be ignored, i.e. they are not passed on to the system. However, the Mouse events (like Move ) will still be raised with the SuppressMouseAction property of the event args set to true . To reenable specific mouse events, set the SuppressMouseAction of the event args to false . See Also 
#### Reference
 Mouse Class Ranorex Namespace