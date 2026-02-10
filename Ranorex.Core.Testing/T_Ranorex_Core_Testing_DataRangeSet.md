# DataRangeSet Class

> **Summary:** A class that represents a collection of DataRange. This class enables to specify a set of ranges e.g. '10-20,33,45-80,90'.


| | DataRangeSet Class |
|---|---|

 
> **Summary:** A class that represents a collection of [DataRange](T_Ranorex_Core_Testing_DataRange.md). This class enables to specify a set of ranges e.g. '10-20,33,45-80,90'.
 Inheritance Hierarchy System Object 
 Ranorex.Core.Testing DataRange 
 Ranorex.Core.Testing DataRangeSet 
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class DataRangeSet : DataRangePublic Class DataRangeSet
	Inherits DataRange
```

 
The DataRangeSet type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [DataRangeSet ](M_Ranorex_Core_Testing_DataRangeSet__ctor.md) | Instantiates a new DataRangeSet that will select all available rows. |
| | [DataRangeSet(IList DataRange )](M_Ranorex_Core_Testing_DataRangeSet__ctor_1.md) | Instantiates a new DataRangeSet with the given ranges. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [MaxRange](P_Ranorex_Core_Testing_DataRangeSet_MaxRange.md) | The maximum value of any range contained in the set. (Overrides [DataRange MaxRange](P_Ranorex_Core_Testing_DataRange_MaxRange.md).) |
| | [MinRange](P_Ranorex_Core_Testing_DataRangeSet_MinRange.md) | The minimum value of any range contained in the set. (Overrides [DataRange MinRange](P_Ranorex_Core_Testing_DataRange_MinRange.md).) |
| | [Ranges](P_Ranorex_Core_Testing_DataRangeSet_Ranges.md) | The ranges this set contains. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Equals(Object)](M_Ranorex_Core_Testing_DataRangeSet_Equals_1.md) | Compares the DataRangeSet to another object instance. Two ranges are equal if the contain the same ranges. The order of the ranges doesn't matter. (Overrides [DataRange Equals(Object)](M_Ranorex_Core_Testing_DataRange_Equals_1.md).) |
| | [Equals(DataRange)](M_Ranorex_Core_Testing_DataRange_Equals.md) | Compares the [DataRange](T_Ranorex_Core_Testing_DataRange.md) to another [DataRange](T_Ranorex_Core_Testing_DataRange.md). (Inherited from [DataRange](T_Ranorex_Core_Testing_DataRange.md).) |
| | [Equals(DataRangeSet)](M_Ranorex_Core_Testing_DataRangeSet_Equals.md) | Compares two data range sets if they are equal. Two range sets are equal if they contain the same ranges. The order of the ranges doesn't matter. |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](M_Ranorex_Core_Testing_DataRangeSet_GetHashCode.md) | Returns a hash code for the DataRangeSet instance. (Overrides [DataRange GetHashCode ](M_Ranorex_Core_Testing_DataRange_GetHashCode.md).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Parse](M_Ranorex_Core_Testing_DataRangeSet_Parse.md) | Parse a DataRangeSet from a given string. Valid strings are e.g. '10,20', '10-20,30-40' or '10,20,30,40-50,60-90,2'. |
| | [ToString](M_Ranorex_Core_Testing_DataRangeSet_ToString.md) | Returns a string representation of the DataRangeSet , e.g. '10-20,32,54,60-920'. (Overrides [DataRange ToString ](M_Ranorex_Core_Testing_DataRange_ToString.md).) |
| | [TryCreateFromIndices](M_Ranorex_Core_Testing_DataRangeSet_TryCreateFromIndices.md) | Will create a new DataRangeSet from a list of given row indices. E.g. the indices '10,11,12,15,23,24' will result in the DataRangeSet '10-12,15,23-24'. |
| | [TryParse](M_Ranorex_Core_Testing_DataRangeSet_TryParse.md) | Tries to parse a new DataRangeSet from a given string. This method never throws an exception. |

 Top See Also 
#### Reference
 Ranorex.Core.Testing Namespace