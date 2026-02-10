# TestReport.BeginTestEntryIterationContainer Method

> **Summary:** Creates a new ITestEntryIterationContainerActivity and pushes it on the ActivityStack.


| | TestReportBeginTestEntryIterationContainer Method |
|---|---|

 
> **Summary:** Creates a new ITestEntryIterationContainerActivity and pushes it on the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md).
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void BeginTestEntryIterationContainer(
	string entryName,
	int iterationCount,
	IterationExecType iterationExecuteType,
	TestEntryActivityType entryActivityType,
	string comment = ""
)Public Shared Sub BeginTestEntryIterationContainer ( 
	entryName As String,
	iterationCount As Integer,
	iterationExecuteType As IterationExecType,
	entryActivityType As TestEntryActivityType,
	Optional comment As String = ""
)
```

 
#### Parameters
 entryName Type: System String 
 The name of the entry that will be iterated over. iterationCount Type: System Int32 
 The data or run iteration count iterationExecuteType Type: IterationExecType 
 The ActivityExecType of this activity.. entryActivityType Type: TestEntryActivityType 
 The type of activity that will be iterated over comment (Optional) Type: System String 
 Additional text for this test container. This will be displayed as detail under the activity name in the report. Remarks Call to BeginTestEntryIterationContainer(String, Int32, IterationExecType, TestEntryActivityType, String) are normally followed by multiple calls to: BeginSmartFolderContainer(String, String, ActivityExecType, Int32, IDictionary String, String , IDictionary String, String , String) , BeginTestCaseContainer(String, String, ActivityExecType, Int32, IDictionary String, String , IDictionary String, String , String) , BeginTestModule(String, Int32, ActivityExecType) , or BeginTestEntryContainer(Int32, String, ActivityExecType, TestEntryActivityType) . For each BeginTestEntryIterationContainer() called, EndTestEntryIterationContainer must be called, too. See Also 
#### Reference
 TestReport Class Ranorex.Core.Reporting Namespace