# TestModuleActivator Class

> **Summary:** Provides functionality to register and resolve factory methods to create ITestModule instances with a specific unique ID and/or name from assemblies.


| | TestModuleActivator Class |
|---|---|

 
> **Summary:** Provides functionality to register and resolve factory methods to create [ITestModule](T_Ranorex_Core_Testing_ITestModule.md) instances with a specific unique ID and/or name from assemblies.
 Inheritance Hierarchy System Object 
 Ranorex.Core.Testing TestModuleActivator 
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class TestModuleActivatorPublic Class TestModuleActivator
```

 
The TestModuleActivator type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [TestModuleActivator](M_Ranorex_Core_Testing_TestModuleActivator__ctor.md) | Initializes a new instance of the TestModuleActivator class |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [IsSystemOrRanorexAssembly](M_Ranorex_Core_Testing_TestModuleActivator_IsSystemOrRanorexAssembly.md) | Determines whether the path to an assembly is a System or Ranorex assembly. |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Register(String, TestModuleActivator TestModuleFactoryMethod)](M_Ranorex_Core_Testing_TestModuleActivator_Register.md) | Registers a new factory method that creates [ITestModule](T_Ranorex_Core_Testing_ITestModule.md) instances with the specified module GUID. |
| | [Register(String, TestModuleActivator TestModuleFactoryMethod, ModuleType)](M_Ranorex_Core_Testing_TestModuleActivator_Register_1.md) | Registers a new factory method that creates [ITestModule](T_Ranorex_Core_Testing_ITestModule.md) instances with the specified module GUID. |
| | [Register(String, TestModuleActivator TestModuleFactoryMethod, ModuleType, Int32)](M_Ranorex_Core_Testing_TestModuleActivator_Register_2.md) | Registers a new factory method that creates [ITestModule](T_Ranorex_Core_Testing_ITestModule.md) instances with the specified module GUID. |
| | [ResolveFactoryMethod](M_Ranorex_Core_Testing_TestModuleActivator_ResolveFactoryMethod.md) | Resolves the factory method that creates [ITestModule](T_Ranorex_Core_Testing_ITestModule.md) instances with the specified module GUID and/or module. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core.Testing Namespace