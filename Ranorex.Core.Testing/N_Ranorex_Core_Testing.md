# Ranorex.Core.Testing Namespace

> **Summary:** Provides classes and functionality for Ranorex test case management.


| | Ranorex.Core.Testing Namespace |
|---|---|

 
> **Summary:** Provides classes and functionality for Ranorex test case management.
 Classes 
| | Class | Description |
|---|---|---|
| | [DataRange](T_Ranorex_Core_Testing_DataRange.md) | Specifies the minimum range and maximum range of the used [DataContext](../Ranorex.Core.Data/T_Ranorex_Core_Data_DataContext.md) instance. |
| | [DataRangeSet](T_Ranorex_Core_Testing_DataRangeSet.md) | A class that represents a collection of [DataRange](T_Ranorex_Core_Testing_DataRange.md). This class enables to specify a set of ranges e.g. '10-20,33,45-80,90'. |
| | [TestModuleActivator](T_Ranorex_Core_Testing_TestModuleActivator.md) | Provides functionality to register and resolve factory methods to create [ITestModule](T_Ranorex_Core_Testing_ITestModule.md) instances with a specific unique ID and/or name from assemblies. |
| | [TestModuleAttribute](T_Ranorex_Core_Testing_TestModuleAttribute.md) | Use to mark a class as a Ranorex test module. The marked class needs to implement the [ITestModule](T_Ranorex_Core_Testing_ITestModule.md) interface. |
| | [TestModuleRunner](T_Ranorex_Core_Testing_TestModuleRunner.md) | Provides functionality to execute [ITestModule](T_Ranorex_Core_Testing_ITestModule.md) instances. |
| | [TestSuite](T_Ranorex_Core_Testing_TestSuite.md) | Provides functionality to create, load, save, and run a test suite. |
| | [TestSuiteRunConfig](T_Ranorex_Core_Testing_TestSuiteRunConfig.md) | Represents a test suite run configuration. |
| | [TestSuiteRunner](T_Ranorex_Core_Testing_TestSuiteRunner.md) | Provides functionality to execute Ranorex test suites. |
| | [TestVariableAttribute](T_Ranorex_Core_Testing_TestVariableAttribute.md) | Use to mark a property as a Ranorex test variable. |

 Interfaces 
| | Interface | Description |
|---|---|---|
| | [IModule](T_Ranorex_Core_Testing_IModule.md) | Represents a module within a test (see ITestContainer ). |
| | [ITestModule](T_Ranorex_Core_Testing_ITestModule.md) | A test module that can be executed by calling the [Run ](M_Ranorex_Core_Testing_ITestModule_Run.md) method. |
| | [ITestSuite](T_Ranorex_Core_Testing_ITestSuite.md) | Represents a test suite. |

 Delegates 
| | Delegate | Description |
|---|---|---|
| | [TestModuleActivator TestModuleFactoryMethod](T_Ranorex_Core_Testing_TestModuleActivator_TestModuleFactoryMethod.md) | A delegate to a factory method returning a new [ITestModule](T_Ranorex_Core_Testing_ITestModule.md) instance. |

 Enumerations 
| | Enumeration | Description |
|---|---|---|
| | [ModuleType](T_Ranorex_Core_Testing_ModuleType.md) | Specifies the type of the test module, i.e. if it is created by the Ranorex Recorder or a user defined module. |
| | [ReportTimeOption](T_Ranorex_Core_Testing_ReportTimeOption.md) | Defines how timestamps are calculated in reports. |

