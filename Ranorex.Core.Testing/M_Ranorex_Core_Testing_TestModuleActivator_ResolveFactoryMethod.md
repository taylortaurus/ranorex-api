# TestModuleActivator.ResolveFactoryMethod Method

> **Summary:** Resolves the factory method that creates ITestModule instances with the specified module GUID and/or module.


| | TestModuleActivatorResolveFactoryMethod Method |
|---|---|

 
> **Summary:** Resolves the factory method that creates [ITestModule](T_Ranorex_Core_Testing_ITestModule.md) instances with the specified module GUID and/or module.
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static TestModuleActivatorTestModuleFactoryMethod ResolveFactoryMethod(
	CaseInsensitiveString moduleGuid,
	string moduleName,
	Type containerType,
	IList<string> assemblyPathsToSearch,
	out TestModuleAttribute moduleAttribute
)Public Shared Function ResolveFactoryMethod ( 
	moduleGuid As CaseInsensitiveString,
	moduleName As String,
	containerType As Type,
	assemblyPathsToSearch As IList(Of String),
	<OutAttribute> ByRef moduleAttribute As TestModuleAttribute
) As TestModuleActivatorTestModuleFactoryMethod
```

 
#### Parameters
 moduleGuid Type: CaseInsensitiveString 
 The GUID of the module created by the returned factory method. moduleName Type: System String 
 The name of the module created by the returned factory method. containerType Type: System Type 
 A Type that resides in the same assembly as the searched test module. assemblyPathsToSearch Type: System.Collections.Generic IList String 
 The paths to assemblies that are searched for the test module. moduleAttribute Type: Ranorex.Core.Testing TestModuleAttribute 
 When this methods returns contains the TestModuleAttribute that the found test module is marked with or null if no test module was found. 
#### Return Value
 Type: TestModuleActivator TestModuleFactoryMethod 
 A factory method that can be used to create the specified ITestModule instance or null if no test module satisfying the specified arguments was found. See Also 
#### Reference
 TestModuleActivator Class Ranorex.Core.Testing Namespace