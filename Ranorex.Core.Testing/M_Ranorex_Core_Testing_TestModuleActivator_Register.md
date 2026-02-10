# TestModuleActivator.Register Method (String, TestModuleActivator.TestModuleFactoryMethod)

> **Summary:** Registers a new factory method that creates ITestModule instances with the specified module GUID.


| | TestModuleActivatorRegister Method (String, TestModuleActivatorTestModuleFactoryMethod) |
|---|---|

 
> **Summary:** Registers a new factory method that creates [ITestModule](T_Ranorex_Core_Testing_ITestModule.md) instances with the specified module GUID.
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Register(
	string moduleGuid,
	TestModuleActivatorTestModuleFactoryMethod factoryMethod
)Public Shared Sub Register ( 
	moduleGuid As String,
	factoryMethod As TestModuleActivatorTestModuleFactoryMethod
)
```

 
#### Parameters
 moduleGuid Type: System String 
 The module GUID of the ITestModule instance created by the specified factory method. factoryMethod Type: Ranorex.Core.Testing TestModuleActivator TestModuleFactoryMethod 
 The factory method that creates ITestModule instances with the specified moduleGuid . See Also 
#### Reference
 TestModuleActivator Class Register Overload Ranorex.Core.Testing Namespace