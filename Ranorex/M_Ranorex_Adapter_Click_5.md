# Adapter.Click Method (Int32, Duration)

> **Summary:** Clicks on the adapter with the left mouse button the specified number of times.


| | AdapterClick Method (Int32, Duration) |
|---|---|

 
> **Summary:** Clicks on the adapter with the left mouse button the specified number of times .
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void Click(
	int times,
	Duration moveTime
)Public Sub Click ( 
	times As Integer,
	moveTime As Duration
)
```

 
#### Parameters
 times Type: System Int32 
 The number of times to click. moveTime Type: Ranorex Duration 
 The time after which the mouse should be at the specified position. Remarks If this method is invoked on a mobile element, Touch will be called internally and the arguments will not be considered. See Also 
#### Reference
 Adapter Class Click Overload Ranorex Namespace