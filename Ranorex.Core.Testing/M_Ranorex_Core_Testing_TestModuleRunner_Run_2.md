# TestModuleRunner.Run Method (ITestModule, CommandLine)

> **Summary:** Runs the specified test module instance, providing its public properties marked with the TestVariableAttribute as variables for data binding. Additionally, parameters are parsed from the specified CommandLine and matching public properties are set.


| | TestModuleRunnerRun Method (ITestModule, CommandLine) |
|---|---|

 
> **Summary:** Runs the specified test module instance, providing its public properties marked with the [TestVariableAttribute](T_Ranorex_Core_Testing_TestVariableAttribute.md) as variables for data binding. Additionally, parameters are parsed from the specified [CommandLine](../Ranorex.Core/T_Ranorex_Core_CommandLine.md) and matching public properties are set.
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Run(
	ITestModule testModule,
	CommandLine commandLine
)Public Shared Sub Run ( 
	testModule As ITestModule,
	commandLine As CommandLine
)
```

 
#### Parameters
 testModule Type: Ranorex.Core.Testing ITestModule 
 The test module instance to run. commandLine Type: Ranorex.Core CommandLine 
 The command line object to use for setting parameter values to instance properties. See Also 
#### Reference
 TestModuleRunner Class Run Overload Ranorex.Core.Testing Namespace