# TestModuleAttribute Class

> **Summary:** Use to mark a class as a Ranorex test module. The marked class needs to implement the ITestModule interface.


| | TestModuleAttribute Class |
|---|---|

 
> **Summary:** Use to mark a class as a Ranorex test module. The marked class needs to implement the [ITestModule](T_Ranorex_Core_Testing_ITestModule.md) interface.
 Inheritance Hierarchy System Object 
 System Attribute 
 Ranorex.Core.Testing TestModuleAttribute 
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class TestModuleAttribute : AttributePublic Class TestModuleAttribute
	Inherits Attribute
```

 
The TestModuleAttribute type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [TestModuleAttribute(String)](M_Ranorex_Core_Testing_TestModuleAttribute__ctor.md) | Creates a new TestModuleAttribute instance of type UserCode. The iterationCount is set to default of 1 to run the module once. |
| | [TestModuleAttribute(String, ModuleType)](M_Ranorex_Core_Testing_TestModuleAttribute__ctor_1.md) | Creates a new TestModuleAttribute instance. The iterationCount is set to default of 1 to run the module once. |
| | [TestModuleAttribute(String, ModuleType, Int32)](M_Ranorex_Core_Testing_TestModuleAttribute__ctor_2.md) | Creates a new TestModuleAttribute instance. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Guid](P_Ranorex_Core_Testing_TestModuleAttribute_Guid.md) | The unique ID of the test module. |
| | [IterationCount](P_Ranorex_Core_Testing_TestModuleAttribute_IterationCount.md) | Gets or sets the iteration count. |
| | [ModuleType](P_Ranorex_Core_Testing_TestModuleAttribute_ModuleType.md) | Gets or sets the type of the module. |
| | [TypeId](https://docs.microsoft.com/dotnet/api/system.attribute.typeid#System_Attribute_TypeId) | When implemented in a derived class, gets a unique identifier for this [Attribute](https://docs.microsoft.com/dotnet/api/system.attribute). (Inherited from [Attribute](https://docs.microsoft.com/dotnet/api/system.attribute).) |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Equals](https://docs.microsoft.com/dotnet/api/system.attribute.equals#System_Attribute_Equals_System_Object_) | Returns a value that indicates whether this instance is equal to a specified object. (Inherited from [Attribute](https://docs.microsoft.com/dotnet/api/system.attribute).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.attribute.gethashcode#System_Attribute_GetHashCode) | Returns the hash code for this instance. (Inherited from [Attribute](https://docs.microsoft.com/dotnet/api/system.attribute).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [IsDefaultAttribute](https://docs.microsoft.com/dotnet/api/system.attribute.isdefaultattribute#System_Attribute_IsDefaultAttribute) | When overridden in a derived class, indicates whether the value of this instance is the default value for the derived class. (Inherited from [Attribute](https://docs.microsoft.com/dotnet/api/system.attribute).) |
| | [Match](https://docs.microsoft.com/dotnet/api/system.attribute.match#System_Attribute_Match_System_Object_) | When overridden in a derived class, returns a value that indicates whether this instance equals a specified object. (Inherited from [Attribute](https://docs.microsoft.com/dotnet/api/system.attribute).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core.Testing Namespace