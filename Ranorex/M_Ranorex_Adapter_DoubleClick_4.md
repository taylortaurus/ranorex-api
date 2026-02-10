# Adapter.DoubleClick Method (MouseButtons)

> **Summary:** DoubleClicks on the adapter with the specified mouse buttons.


| | AdapterDoubleClick Method (MouseButtons) |
|---|---|

 
> **Summary:** DoubleClicks on the adapter with the specified mouse buttons.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void DoubleClick(
	MouseButtons buttons
)Public Sub DoubleClick ( 
	buttons As MouseButtons
)
```

 
#### Parameters
 buttons Type: System.Windows.Forms MouseButtons 
 A bit-wise combination of MouseButtons values that specify the mouse buttons for this action. Remarks If this method is invoked on a mobile element, Touch will be called twice internally and the arguments will not be considered. See Also 
#### Reference
 Adapter Class DoubleClick Overload Ranorex Namespace