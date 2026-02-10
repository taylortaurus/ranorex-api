# ReportLevel.CompareTo Method (Object)

> **Summary:** Compares the current instance with another object of the same type.


| | ReportLevelCompareTo Method (Object) |
|---|---|

 
> **Summary:** Compares the current instance with another object of the same type.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic int CompareTo(
	Object obj
)Public Function CompareTo ( 
	obj As Object
) As Integer
```

 
#### Parameters
 obj Type: System Object 
 An object to compare with this instance. 
#### Return Value
 Type: Int32 
 A 32-bit signed integer that indicates the relative order of the objects being compared. The return value has these meanings: 
| Value | Meaning |
|---|---|
| Less than zero | This instance is less than obj . |
| Zero | This instance is equal to obj . |
| Greater than zero | This instance is greater than obj . |

 
#### Implements
 IComparable CompareTo(Object) 
 Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | obj is not of type [ReportLevel](T_Ranorex_ReportLevel.md). |

 See Also 
#### Reference
 ReportLevel Structure CompareTo Overload Ranorex Namespace