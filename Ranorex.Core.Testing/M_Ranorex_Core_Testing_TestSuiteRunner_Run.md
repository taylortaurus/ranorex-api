# TestSuiteRunner.Run Method (Type, String)

> **Summary:** Runs the test suite which is contained in the same directory with the same name as the assembly containing the specified container type, or a file explicitly specified in the command line arguments. For example 'MyTestProject1.exe' tries to load 'MyTestProject1.rxtst'.


| | TestSuiteRunnerRun Method (Type, String) |
|---|---|

 
> **Summary:** Runs the test suite which is contained in the same directory with the same name as the assembly containing the specified container type, or a file explicitly specified in the command line arguments. For example 'MyTestProject1.exe' tries to load 'MyTestProject1.rxtst'.
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static int Run(
	Type containerType,
	string cmdLineArgs
)Public Shared Function Run ( 
	containerType As Type,
	cmdLineArgs As String
) As Integer
```

 
#### Parameters
 containerType Type: System Type 
 Specifies a type which must be located in the main test suite assembly. cmdLineArgs Type: System String 
 The command line arguments. 
#### Return Value
 Type: Int32 
 An error code which can be used as a return value for command line execution (0 = Success, -1 = Failure) See Also 
#### Reference
 TestSuiteRunner Class Run Overload Ranorex.Core.Testing Namespace