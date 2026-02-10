# ITestSuite.GetTestContainer Method

> **Summary:** Gets the 'test case' or 'smart folder' with the specified name from the test suite.


| | ITestSuiteGetTestContainer Method |
|---|---|

 
> **Summary:** Gets the 'test case' or 'smart folder' with the specified name from the test suite.
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyITestContainer GetTestContainer(
	string name
)Function GetTestContainer ( 
	name As String
) As ITestContainer
```

 
#### Parameters
 name Type: System String 
 The test 'test case' or 'smart folder'. 
#### Return Value
 Type: ITestContainer 
 The 'test case' or 'smart folder' with the specified name or null if there is no test container with such a name within the test suite. See Also 
#### Reference
 ITestSuite Interface Ranorex.Core.Testing Namespace