# TestSuiteRunConfig Class

> **Summary:** Represents a test suite run configuration.


| | TestSuiteRunConfig Class |
|---|---|

 
> **Summary:** Represents a test suite run configuration.
 Inheritance Hierarchy System Object 
 Ranorex.Core.Testing TestSuiteRunConfig 
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class TestSuiteRunConfig : IComparable<TestSuiteRunConfig>Public Class TestSuiteRunConfig
	Implements IComparable(Of TestSuiteRunConfig)
```

 
The TestSuiteRunConfig type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [TestSuiteRunConfig(XmlNode, TestSuite)](M_Ranorex_Core_Testing_TestSuiteRunConfig__ctor.md) | Initializes a new instance of the TestSuiteRunConfig class. |
| | [TestSuiteRunConfig(String, TestSuite)](M_Ranorex_Core_Testing_TestSuiteRunConfig__ctor_1.md) | Initializes a new instance of the TestSuiteRunConfig class. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Name](P_Ranorex_Core_Testing_TestSuiteRunConfig_Name.md) | Gets or sets the run configuration name. |
| | [TestContainers](P_Ranorex_Core_Testing_TestSuiteRunConfig_TestContainers.md) | Gets the run configuration test containers. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [AddTestContainer](M_Ranorex_Core_Testing_TestSuiteRunConfig_AddTestContainer.md) | Adds a test container to the run configuration. |
| | [CompareTo](M_Ranorex_Core_Testing_TestSuiteRunConfig_CompareTo.md) | Compares the current TestSuiteRunConfig with another TestSuiteRunConfig . |
| | [ContainsActiveTestContainer](M_Ranorex_Core_Testing_TestSuiteRunConfig_ContainsActiveTestContainer.md) | Determines whether this run configuration contains a ITestContainer with the specified testContainer . |
| | [CreateCopy](M_Ranorex_Core_Testing_TestSuiteRunConfig_CreateCopy.md) | Creates a deep copy of this run configuration. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetActiveTestContainers](M_Ranorex_Core_Testing_TestSuiteRunConfig_GetActiveTestContainers.md) | Gets all run configuration test containers which are actually in the test suite run configeration. |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetRunConfigFixName](M_Ranorex_Core_Testing_TestSuiteRunConfig_GetRunConfigFixName.md) | Gets a valid run configuration name. |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetXMLNode](M_Ranorex_Core_Testing_TestSuiteRunConfig_GetXMLNode.md) | Gets an XML node containing the definition of this run configuration. |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [RefreshCheckStates](M_Ranorex_Core_Testing_TestSuiteRunConfig_RefreshCheckStates.md) | Refreshes the run configuration check states. |
| | [ToString](M_Ranorex_Core_Testing_TestSuiteRunConfig_ToString.md) | Returns a [String](https://docs.microsoft.com/dotnet/api/system.string) that represents the name of this instance. (Overrides [Object ToString ](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString).) |

 Top See Also 
#### Reference
 Ranorex.Core.Testing Namespace