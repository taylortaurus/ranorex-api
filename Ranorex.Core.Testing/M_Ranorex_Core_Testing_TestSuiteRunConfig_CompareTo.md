# TestSuiteRunConfig.CompareTo Method

> **Summary:** Compares the current TestSuiteRunConfig with another TestSuiteRunConfig.


| | TestSuiteRunConfigCompareTo Method |
|---|---|

 
> **Summary:** Compares the current [TestSuiteRunConfig](T_Ranorex_Core_Testing_TestSuiteRunConfig.md) with another [TestSuiteRunConfig](T_Ranorex_Core_Testing_TestSuiteRunConfig.md).
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic int CompareTo(
	TestSuiteRunConfig other
)Public Function CompareTo ( 
	other As TestSuiteRunConfig
) As Integer
```

 
#### Parameters
 other Type: Ranorex.Core.Testing TestSuiteRunConfig 
 An TestSuiteRunConfig to compare with this object. 
#### Return Value
 Type: Int32 
 A 32-bit signed integer that indicates the relative order of the objects being compared. The sorting is ascending by name. The return value has the following meanings: Value Meaning Less than zero This TestSuiteRunConfig is less than the other parameter. Zero This TestSuiteRunConfig is equal to other . Greater than zero This TestSuiteRunConfig is greater than other . 
#### Implements
 IComparable T CompareTo(T) 
 See Also 
#### Reference
 TestSuiteRunConfig Class Ranorex.Core.Testing Namespace