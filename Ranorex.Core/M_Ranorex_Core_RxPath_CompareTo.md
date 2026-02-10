# RxPath.CompareTo Method

> **Summary:** Compares the current path with another path.


| | RxPathCompareTo Method |
|---|---|

 
> **Summary:** Compares the current path with another path.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic int CompareTo(
	RxPath other
)Public Function CompareTo ( 
	other As RxPath
) As Integer
```

 
#### Parameters
 other Type: Ranorex.Core RxPath 
 A path to compare with this path. 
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
 RxPath Class Ranorex.Core Namespace