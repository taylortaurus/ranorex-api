# TestReport Methods

> **Summary:** Creates a new TestContainerActivity of type SmartFolder and pushes it on the ActivityStack.


| | TestReport Methods |
|---|---|

 
The [TestReport](T_Ranorex_Core_Reporting_TestReport.md) type exposes the following members.
 Methods 
| | Name | Description |
|---|---|---|
| | [BeginSmartFolderContainer](M_Ranorex_Core_Reporting_TestReport_BeginSmartFolderContainer.md) | Creates a new TestContainerActivity of type SmartFolder and pushes it on the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md). |
| | [BeginTestCaseContainer](M_Ranorex_Core_Reporting_TestReport_BeginTestCaseContainer.md) | Creates a new TestContainerActivity of type TestCase and pushes it on the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md). |
| | [BeginTestContainerSetup](M_Ranorex_Core_Reporting_TestReport_BeginTestContainerSetup.md) | Creates a new Activity of type Setup container and pushes it on the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md). |
| | [BeginTestContainerTeardown](M_Ranorex_Core_Reporting_TestReport_BeginTestContainerTeardown.md) | Creates a new Activity of type Teardown container and pushes it on the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md). |
| | [BeginTestEntryContainer](M_Ranorex_Core_Reporting_TestReport_BeginTestEntryContainer.md) | Creates a new TestEntryContainerActivity and pushes it on the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md). |
| | [BeginTestEntryIterationContainer](M_Ranorex_Core_Reporting_TestReport_BeginTestEntryIterationContainer.md) | Creates a new ITestEntryIterationContainerActivity and pushes it on the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md). |
| | [BeginTestModule](M_Ranorex_Core_Reporting_TestReport_BeginTestModule.md) | Creates a new TestModuleActivity and pushes it on the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md). |
| | [BeginTestSuite(String)](M_Ranorex_Core_Reporting_TestReport_BeginTestSuite.md) | Creates a new TestSuiteActivity and pushes it on the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md). |
| | [BeginTestSuite(String, String)](M_Ranorex_Core_Reporting_TestReport_BeginTestSuite_1.md) | Creates a new TestSuiteActivity and pushes it on the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md). |
| | [BeginTestSuite(String, String, IDictionary String, String )](M_Ranorex_Core_Reporting_TestReport_BeginTestSuite_2.md) | Creates a new TestSuiteActivity and pushes it on the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md). |
| | [Clear](M_Ranorex_Core_Reporting_TestReport_Clear.md) | Clears the current test report, removing all information logged up to this point. |
| | [EndSmartFolderContainer ](M_Ranorex_Core_Reporting_TestReport_EndSmartFolderContainer.md) | Removes the current TestContainerActivity of type SmartFolder from the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md), with the result calculated from its child items. |
| | [EndSmartFolderContainer(TestResult)](M_Ranorex_Core_Reporting_TestReport_EndSmartFolderContainer_1.md) | Removes the current TestContainerActivity of type SmartFolder from the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md) and updates its TestResult . |
| | [EndTestCaseContainer ](M_Ranorex_Core_Reporting_TestReport_EndTestCaseContainer.md) | Removes the current TestContainerActivity of type TestCase from the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md), with the result calculated from its child items. |
| | [EndTestCaseContainer(TestResult)](M_Ranorex_Core_Reporting_TestReport_EndTestCaseContainer_1.md) | Removes the current TestContainerActivity of type TestCase from the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md) and updates its TestResult . |
| | [EndTestContainerSetup ](M_Ranorex_Core_Reporting_TestReport_EndTestContainerSetup.md) | Removes the current Activity of type Setup from the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md). |
| | [EndTestContainerSetup(TestResult)](M_Ranorex_Core_Reporting_TestReport_EndTestContainerSetup_1.md) | Removes the current Activity of type Setup from the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md) and updates its TestResult . |
| | [EndTestContainerTeardown ](M_Ranorex_Core_Reporting_TestReport_EndTestContainerTeardown.md) | Removes the current Activity of type Teardown from the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md). |
| | [EndTestContainerTeardown(TestResult)](M_Ranorex_Core_Reporting_TestReport_EndTestContainerTeardown_1.md) | Removes the current Activity of type Teardown from the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md) and updates its TestResult . |
| | [EndTestEntryContainer ](M_Ranorex_Core_Reporting_TestReport_EndTestEntryContainer.md) | Removes the current ITestIterableActivity from the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md), with the result calculated from its child items. |
| | [EndTestEntryContainer(TestResult)](M_Ranorex_Core_Reporting_TestReport_EndTestEntryContainer_1.md) | Removes the current ITestIterableActivity from the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md) and updates its TestResult . |
| | [EndTestEntryIterationContainer ](M_Ranorex_Core_Reporting_TestReport_EndTestEntryIterationContainer.md) | Removes the current TestEntryIterationContainerActivity from the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md), with the result calculated from its child items. |
| | [EndTestEntryIterationContainer(TestResult)](M_Ranorex_Core_Reporting_TestReport_EndTestEntryIterationContainer_1.md) | Removes the current TestEntryIterationContainerActivity from the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md) and updates its TestResult . |
| | [EndTestModule ](M_Ranorex_Core_Reporting_TestReport_EndTestModule.md) | Removes the current TestModuleActivity from the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md). The module is marked as 'Failed' if the module contains any 'Failure' level messages. |
| | [EndTestModule(TestResult)](M_Ranorex_Core_Reporting_TestReport_EndTestModule_1.md) | Removes the current TestModuleActivity from the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md). |
| | [EndTestSuite ](M_Ranorex_Core_Reporting_TestReport_EndTestSuite.md) | Removes the current TestSuiteActivity from the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md), with the result calculated from its child items. |
| | [EndTestSuite(TestResult)](M_Ranorex_Core_Reporting_TestReport_EndTestSuite_1.md) | Removes the current TestSuiteActivity from the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md) and updates its TestResult . |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [HasTimePlaceholders](M_Ranorex_Core_Reporting_TestReport_HasTimePlaceholders.md) | Determines whether the specified path contains time-dependent placeholder values. |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [SaveLocalScreenshotBuffer](M_Ranorex_Core_Reporting_TestReport_SaveLocalScreenshotBuffer.md) | Saves all screenshots stored in the local screenshot buffer associated with the current test module activity. |
| | [SaveReport](M_Ranorex_Core_Reporting_TestReport_SaveReport.md) | Forces the current report to be saved to the configured file name. |
| | [SetCurrentTestResult](M_Ranorex_Core_Reporting_TestReport_SetCurrentTestResult.md) | Sets the test result for the currently active test container or test module. |
| | [Setup(ReportLevel, String, Boolean)](M_Ranorex_Core_Reporting_TestReport_Setup.md) | Sets up the reporting environment. |
| | [Setup(ReportLevel, String, Boolean, String)](M_Ranorex_Core_Reporting_TestReport_Setup_3.md) | Sets up the reporting environment. |
| | [Setup(ReportLevel, String, Boolean, Boolean, Duration)](M_Ranorex_Core_Reporting_TestReport_Setup_1.md) | Sets up the reporting environment. |
| | [Setup(ReportLevel, String, Boolean, Boolean, Duration, String)](M_Ranorex_Core_Reporting_TestReport_Setup_2.md) | Sets up the reporting environment. |
| | [SetVideoRecordingProviderFactory](M_Ranorex_Core_Reporting_TestReport_SetVideoRecordingProviderFactory.md) | Override the default IVideoRecordingProvider to be used with the test report. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 TestReport Class Ranorex.Core.Reporting Namespace