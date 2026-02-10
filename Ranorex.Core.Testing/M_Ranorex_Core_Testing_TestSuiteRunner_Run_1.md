# TestSuiteRunner.Run Method (Type, String, String)

> **Summary:** Runs the test suite which is passed as an XML string.


| | TestSuiteRunnerRun Method (Type, String, String) |
|---|---|

 
> **Summary:** Runs the test suite which is passed as an XML string.
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static int Run(
	Type containerType,
	string cmdLineArgs,
	string testSuiteXml
)Public Shared Function Run ( 
	containerType As Type,
	cmdLineArgs As String,
	testSuiteXml As String
) As Integer
```

 
#### Parameters
 containerType Type: System Type 
 Specifies a type which must be located in the main test suite assembly. cmdLineArgs Type: System String 
 The command line arguments. testSuiteXml Type: System String 
 A string containing the test suite data in XML format. 
#### Return Value
 Type: Int32 
 An error code which can be used as a return value for command line execution (0 = Success, -1 = Failure) See Also 
#### Reference
 TestSuiteRunner Class Run Overload Ranorex.Core.Testing Namespace