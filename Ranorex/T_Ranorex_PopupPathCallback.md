# PopupPathCallback Delegate

> **Summary:** A callback to notify the client of unexpected dialogs/popups.


| | PopupPathCallback Delegate |
|---|---|

 
> **Summary:** A callback to notify the client of unexpected dialogs/popups.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic delegate void PopupPathCallback(
	RxPath path,
	Element target
)Public Delegate Sub PopupPathCallback ( 
	path As RxPath,
	target As Element
)
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The RanoreXPath originally specified. target Type: Ranorex.Core Element 
 The target element found. See Also 
#### Reference
 Ranorex Namespace