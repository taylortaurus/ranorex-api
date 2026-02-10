# TestModuleRunner Class

> **Summary:** Provides functionality to execute ITestModule instances.


| | TestModuleRunner Class |
|---|---|

 
> **Summary:** Provides functionality to execute [ITestModule](T_Ranorex_Core_Testing_ITestModule.md) instances.
 Inheritance Hierarchy System Object 
 Ranorex.Core.Testing TestModuleRunner 
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class TestModuleRunnerPublic Class TestModuleRunner
```

 
The TestModuleRunner type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [TestModuleRunner](M_Ranorex_Core_Testing_TestModuleRunner__ctor.md) | Initializes a new instance of the TestModuleRunner class with a specified test module instance. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Run ](M_Ranorex_Core_Testing_TestModuleRunner_Run.md) | Runs the configured test module instance, providing its public properties marked with the [TestVariableAttribute](T_Ranorex_Core_Testing_TestVariableAttribute.md) as variables for data binding. |
| | [Run(ITestModule)](M_Ranorex_Core_Testing_TestModuleRunner_Run_1.md) | Runs the specified test module instance, providing its public properties marked with the [TestVariableAttribute](T_Ranorex_Core_Testing_TestVariableAttribute.md) as variables for data binding. |
| | [Run(ITestModule, CommandLine)](M_Ranorex_Core_Testing_TestModuleRunner_Run_2.md) | Runs the specified test module instance, providing its public properties marked with the [TestVariableAttribute](T_Ranorex_Core_Testing_TestVariableAttribute.md) as variables for data binding. Additionally, parameters are parsed from the specified [CommandLine](../Ranorex.Core/T_Ranorex_Core_CommandLine.md) and matching public properties are set. |
| | [RunStandalone(ITestModule, String, Boolean)](M_Ranorex_Core_Testing_TestModuleRunner_RunStandalone.md) | Runs the specified module instance in a standalone context and sets up reporting. |
| | [RunStandalone(ITestModule, String, Boolean, String, CaseInsensitiveString)](M_Ranorex_Core_Testing_TestModuleRunner_RunStandalone_1.md) | Runs the specified module instance in a standalone context. For Ranorex internal use only. |
| | [SetReferencedAssemblies](M_Ranorex_Core_Testing_TestModuleRunner_SetReferencedAssemblies.md) | Sets a list of additionally referenced assemblies. |
| | [SetupStandalone](M_Ranorex_Core_Testing_TestModuleRunner_SetupStandalone.md) | Sets up a standalone module run. Assembly names can be passed for additionally needed references, separated by a pipe ('|') character. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core.Testing Namespace