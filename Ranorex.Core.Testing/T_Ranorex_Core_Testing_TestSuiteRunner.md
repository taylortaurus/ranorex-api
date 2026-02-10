# TestSuiteRunner Class

> **Summary:** Provides functionality to execute Ranorex test suites.


| | TestSuiteRunner Class |
|---|---|

 
> **Summary:** Provides functionality to execute Ranorex test suites.
 Inheritance Hierarchy System Object 
 Ranorex.Core.Testing TestSuiteRunner 
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class TestSuiteRunnerPublic Class TestSuiteRunner
```

 
The TestSuiteRunner type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [TestSuiteRunner](M_Ranorex_Core_Testing_TestSuiteRunner__ctor.md) | Initializes a new instance of the TestSuiteRunner class |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [RunAborted](P_Ranorex_Core_Testing_TestSuiteRunner_RunAborted.md) | Gets or sets a value indicating whether the current run has been aborted. If true , the test suite is currently in a tear-down phase. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Run(Type, String)](M_Ranorex_Core_Testing_TestSuiteRunner_Run.md) | Runs the test suite which is contained in the same directory with the same name as the assembly containing the specified container type, or a file explicitly specified in the command line arguments. For example 'MyTestProject1.exe' tries to load 'MyTestProject1.rxtst'. |
| | [Run(Type, String, String)](M_Ranorex_Core_Testing_TestSuiteRunner_Run_1.md) | Runs the test suite which is passed as an XML string. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top Events 
| | Name | Description |
|---|---|---|
| | [TestRunCompleted](E_Ranorex_Core_Testing_TestSuiteRunner_TestRunCompleted.md) | Occurs when the test run for a test suite is about to complete. |

 Top See Also 
#### Reference
 Ranorex.Core.Testing Namespace