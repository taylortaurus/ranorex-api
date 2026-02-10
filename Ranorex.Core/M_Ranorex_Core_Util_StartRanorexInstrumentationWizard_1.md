# Util.StartRanorexInstrumentationWizard Method (String, IDictionary(String, String), Process)

> **Summary:** Starts the ranorex instrumentation wizard.


| | UtilStartRanorexInstrumentationWizard Method (String, IDictionaryString, String, Process) |
|---|---|

 
> **Summary:** Starts the ranorex instrumentation wizard.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool StartRanorexInstrumentationWizard(
	string pageName,
	IDictionary<string, string> props,
	out Process process
)Public Shared Function StartRanorexInstrumentationWizard ( 
	pageName As String,
	props As IDictionary(Of String, String),
	<OutAttribute> ByRef process As Process
) As Boolean
```

 
#### Parameters
 pageName Type: System String 
 Name of the page to show. props Type: System.Collections.Generic IDictionary String , String 
 Additional properties passed to the wizard. process Type: System.Diagnostics Process 
 Out parameter containing the created process 
#### Return Value
 Type: Boolean 
 A value indicating if the wizard could successfully be started. See Also 
#### Reference
 Util Class StartRanorexInstrumentationWizard Overload Ranorex.Core Namespace