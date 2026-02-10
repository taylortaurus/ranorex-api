# TestReport.SaveLocalScreenshotBuffer Method

> **Summary:** Saves all screenshots stored in the local screenshot buffer associated with the current test module activity.


| | TestReportSaveLocalScreenshotBuffer Method |
|---|---|

 
> **Summary:** Saves all screenshots stored in the local screenshot buffer associated with the current test module activity.
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void SaveLocalScreenshotBuffer()Public Shared Sub SaveLocalScreenshotBuffer
```

 Remarks Note that this only works within an active TestModuleActivity and that only TracingScreenshotCountLocal screenshots are stored in the buffer and are discarded if new report items are added. See Also 
#### Reference
 TestReport Class Ranorex.Core.Reporting Namespace