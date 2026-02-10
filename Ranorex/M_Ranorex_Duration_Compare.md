# Duration.Compare Method

> **Summary:** Compares two Duration objects and returns an indication of their relative values.


| | DurationCompare Method |
|---|---|

 
> **Summary:** Compares two [Duration](T_Ranorex_Duration.md) objects and returns an indication of their relative values.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static int Compare(
	Duration d1,
	Duration d2
)Public Shared Function Compare ( 
	d1 As Duration,
	d2 As Duration
) As Integer
```

 
#### Parameters
 d1 Type: Ranorex Duration 
 The first duration. d2 Type: Ranorex Duration 
 The second duration. 
#### Return Value
 Type: Int32 
 A 32-bit signed integer that indicates the relative order of the objects being compared. The return value has these meanings: 
| Value | Meaning |
|---|---|
| Less than zero | d1 is less than d2 . |
| Zero | d1 is equal to d2 . |
| Greater than zero | d1 is greater than d2 . |

 See Also 
#### Reference
 Duration Class Ranorex Namespace