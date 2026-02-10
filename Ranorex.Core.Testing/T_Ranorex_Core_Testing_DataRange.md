# DataRange Class

> **Summary:** Specifies the minimum range and maximum range of the used DataContext instance.


| | DataRange Class |
|---|---|

 
> **Summary:** Specifies the minimum range and maximum range of the used [DataContext](../Ranorex.Core.Data/T_Ranorex_Core_Data_DataContext.md) instance.
 Inheritance Hierarchy System Object 
 Ranorex.Core.Testing DataRange 
 Ranorex.Core.Testing DataRangeSet 
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class DataRangePublic Class DataRange
```

 
The DataRange type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [DataRange ](M_Ranorex_Core_Testing_DataRange__ctor.md) | Initializes a new instance of the DataRange class |
| | [DataRange(Int32, Int32)](M_Ranorex_Core_Testing_DataRange__ctor_1.md) | Initializes a new instance of the DataRange .class. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [FullRange](P_Ranorex_Core_Testing_DataRange_FullRange.md) | Returns a DataRange instance that will select all available datarows. |
| | [MaxRange](P_Ranorex_Core_Testing_DataRange_MaxRange.md) | Gets or sets the maximum range. |
| | [MinRange](P_Ranorex_Core_Testing_DataRange_MinRange.md) | Gets or sets the minimum range. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Equals(Object)](M_Ranorex_Core_Testing_DataRange_Equals_1.md) | Compares the DataRange to another object instance. (Overrides [Object Equals(Object)](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_).) |
| | [Equals(DataRange)](M_Ranorex_Core_Testing_DataRange_Equals.md) | Compares the DataRange to another DataRange . |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](M_Ranorex_Core_Testing_DataRange_GetHashCode.md) | Returnes a hashcode for this object instance. (Overrides [Object GetHashCode ](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Parse](M_Ranorex_Core_Testing_DataRange_Parse.md) | Parses a DataRange from a given string. |
| | [ToString](M_Ranorex_Core_Testing_DataRange_ToString.md) | Create a string representation of the DataRange. (Overrides [Object ToString ](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString).) |
| | [TryCreateFromIndices](M_Ranorex_Core_Testing_DataRange_TryCreateFromIndices.md) | Creates a DataRange from a set of indices. The method will check if the indices represent a contineous range and if so will return this range. E.g. '10,11,12' will return the range '10-12' but the indices '10,12' will return null. |
| | [TryParse](M_Ranorex_Core_Testing_DataRange_TryParse.md) | Tries to parse a DataRange from a given string. This method never throws an exception. |

 Top See Also 
#### Reference
 Ranorex.Core.Testing Namespace