# Duration.CompareTo Method (Duration)

> **Summary:** Compares the current duration with another duration object.


| | DurationCompareTo Method (Duration) |
|---|---|

 
> **Summary:** Compares the current duration with another duration object.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic int CompareTo(
	Duration other
)Public Function CompareTo ( 
	other As Duration
) As Integer
```

 
#### Parameters
 other Type: Ranorex Duration 
 A duration to compare with this instance. 
#### Return Value
 Type: Int32 
 A 32-bit signed integer that indicates the relative order of the objects being compared. The return value has the following meanings: 
| Value | Meaning |
|---|---|
| Less than zero | This instance is less than other . |
| Zero | This instance is equal to other . |
| Greater than zero | This instance is greater than other . |

 
#### Implements
 IComparable T CompareTo(T) 
 See Also 
#### Reference
 Duration Class CompareTo Overload Ranorex Namespace