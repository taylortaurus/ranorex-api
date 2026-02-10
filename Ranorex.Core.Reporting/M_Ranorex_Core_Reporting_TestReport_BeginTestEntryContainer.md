# TestReport.BeginTestEntryContainer Method

> **Summary:** Creates a new TestEntryContainerActivity and pushes it on the ActivityStack.


| | TestReportBeginTestEntryContainer Method |
|---|---|

 
> **Summary:** Creates a new TestEntryContainerActivity and pushes it on the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md).
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void BeginTestEntryContainer(
	int iterationIndex,
	string entryName,
	ActivityExecType executeType,
	TestEntryActivityType entryActivityType
)Public Shared Sub BeginTestEntryContainer ( 
	iterationIndex As Integer,
	entryName As String,
	executeType As ActivityExecType,
	entryActivityType As TestEntryActivityType
)
```

 
#### Parameters
 iterationIndex Type: System Int32 
 The index of the iteration (starts at one by convention). entryName Type: System String 
 The name of the TestSuiteEntry . executeType Type: ActivityExecType 
 The ActivityExecType of this activity. entryActivityType Type: TestEntryActivityType 
 The TestEntryActivityType of this activity. Remarks For each BeginTestEntryContainer() called, EndTestEntryContainer() must be called, too. See Also 
#### Reference
 TestReport Class Ranorex.Core.Reporting Namespace