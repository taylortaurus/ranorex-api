# TestReport.BeginSmartFolderContainer Method

> **Summary:** Creates a new TestContainerActivity of type SmartFolder and pushes it on the ActivityStack.


| | TestReportBeginSmartFolderContainer Method |
|---|---|

 
> **Summary:** Creates a new TestContainerActivity of type SmartFolder and pushes it on the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md).
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void BeginSmartFolderContainer(
	string containerName,
	string comment = null,
	ActivityExecType executeType = ActivityExecType.Execute,
	int iterationIndex = 1,
	IDictionary<string, string> dataRowOrParams = null,
	IDictionary<string, string> parametermasks = null,
	string iterationLabel = null
)Public Shared Sub BeginSmartFolderContainer ( 
	containerName As String,
	Optional comment As String = Nothing,
	Optional executeType As ActivityExecType = ActivityExecType.Execute,
	Optional iterationIndex As Integer = 1,
	Optional dataRowOrParams As IDictionary(Of String, String) = Nothing,
	Optional parametermasks As IDictionary(Of String, String) = Nothing,
	Optional iterationLabel As String = Nothing
)
```

 
#### Parameters
 containerName Type: System String 
 The name of the 'smart folder'. comment (Optional) Type: System String 
 Additional text for this test container. This will be displayed as detail under the activity name in the report. executeType (Optional) Type: ActivityExecType 
 Used to indicate the context the TestContainerActivity run in. iterationIndex (Optional) Type: System Int32 
 The index of the iteration (starts at one by convention). dataRowOrParams (Optional) Type: System.Collections.Generic IDictionary String , String 
 The current 'data row' or 'params' of the 'smart folder' parametermasks (Optional) Type: System.Collections.Generic IDictionary String , String 
 The current mask status of the params iterationLabel (Optional) Type: System String 
 The label of the iteration in report. Remarks For each BeginSmartFolderContainer(String, String, ActivityExecType, Int32, IDictionary String, String , IDictionary String, String , String) called, EndSmartFolderContainer must be called, too. See Also 
#### Reference
 TestReport Class Ranorex.Core.Reporting Namespace