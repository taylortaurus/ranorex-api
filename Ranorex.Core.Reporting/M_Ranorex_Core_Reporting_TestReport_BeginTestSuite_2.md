# TestReport.BeginTestSuite Method (String, String, IDictionary(String, String))

> **Summary:** Creates a new TestSuiteActivity and pushes it on the ActivityStack.


| | TestReportBeginTestSuite Method (String, String, IDictionaryString, String) |
|---|---|

 
> **Summary:** Creates a new TestSuiteActivity and pushes it on the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md).
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void BeginTestSuite(
	string testSuiteName,
	string runLabel,
	IDictionary<string, string> parameters
)Public Shared Sub BeginTestSuite ( 
	testSuiteName As String,
	runLabel As String,
	parameters As IDictionary(Of String, String)
)
```

 
#### Parameters
 testSuiteName Type: System String 
 The name of the test suite. runLabel Type: System String 
 An optional run label. This will be displayed below the testsuite name in the report header section. parameters Type: System.Collections.Generic IDictionary String , String 
 A list of parameters for the test suite. This will be displayed as key/value pairs in the report header section. See Also 
#### Reference
 TestReport Class BeginTestSuite Overload Ranorex.Core.Reporting Namespace