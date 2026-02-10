# ReportLevel.CompareTo Method (ReportLevel)

> **Summary:** Compares the current instance with another report level.


| | ReportLevelCompareTo Method (ReportLevel) |
|---|---|

 
> **Summary:** Compares the current instance with another report level.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic int CompareTo(
	ReportLevel other
)Public Function CompareTo ( 
	other As ReportLevel
) As Integer
```

 
#### Parameters
 other Type: Ranorex ReportLevel 
 A report level to compare with this instance. 
#### Return Value
 Type: Int32 
 A 32-bit signed integer that indicates the relative order of the objects being compared. The return value has these meanings: 
| Value | Meaning |
|---|---|
| Less than zero | This instance is less than other . |
| Zero | This instance is equal to other . |
| Greater than zero | This instance is greater than other . |

 
#### Implements
 IComparable T CompareTo(T) 
 See Also 
#### Reference
 ReportLevel Structure CompareTo Overload Ranorex Namespace