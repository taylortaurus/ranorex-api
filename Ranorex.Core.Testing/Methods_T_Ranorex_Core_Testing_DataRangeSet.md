# DataRangeSet Methods

> **Summary:** Compares the DataRangeSet to another object instance. Two ranges are equal if the contain the same ranges. The order of the ranges doesn't matter.


| | DataRangeSet Methods |
|---|---|

 
The [DataRangeSet](T_Ranorex_Core_Testing_DataRangeSet.md) type exposes the following members.
 Methods 
| | Name | Description |
|---|---|---|
| | [Equals(Object)](M_Ranorex_Core_Testing_DataRangeSet_Equals_1.md) | Compares the [DataRangeSet](T_Ranorex_Core_Testing_DataRangeSet.md) to another object instance. Two ranges are equal if the contain the same ranges. The order of the ranges doesn't matter. (Overrides [DataRange Equals(Object)](M_Ranorex_Core_Testing_DataRange_Equals_1.md).) |
| | [Equals(DataRange)](M_Ranorex_Core_Testing_DataRange_Equals.md) | Compares the [DataRange](T_Ranorex_Core_Testing_DataRange.md) to another [DataRange](T_Ranorex_Core_Testing_DataRange.md). (Inherited from [DataRange](T_Ranorex_Core_Testing_DataRange.md).) |
| | [Equals(DataRangeSet)](M_Ranorex_Core_Testing_DataRangeSet_Equals.md) | Compares two data range sets if they are equal. Two range sets are equal if they contain the same ranges. The order of the ranges doesn't matter. |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](M_Ranorex_Core_Testing_DataRangeSet_GetHashCode.md) | Returns a hash code for the [DataRangeSet](T_Ranorex_Core_Testing_DataRangeSet.md) instance. (Overrides [DataRange GetHashCode ](M_Ranorex_Core_Testing_DataRange_GetHashCode.md).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Parse](M_Ranorex_Core_Testing_DataRangeSet_Parse.md) | Parse a [DataRangeSet](T_Ranorex_Core_Testing_DataRangeSet.md) from a given string. Valid strings are e.g. '10,20', '10-20,30-40' or '10,20,30,40-50,60-90,2'. |
| | [ToString](M_Ranorex_Core_Testing_DataRangeSet_ToString.md) | Returns a string representation of the [DataRangeSet](T_Ranorex_Core_Testing_DataRangeSet.md), e.g. '10-20,32,54,60-920'. (Overrides [DataRange ToString ](M_Ranorex_Core_Testing_DataRange_ToString.md).) |
| | [TryCreateFromIndices](M_Ranorex_Core_Testing_DataRangeSet_TryCreateFromIndices.md) | Will create a new [DataRangeSet](T_Ranorex_Core_Testing_DataRangeSet.md) from a list of given row indices. E.g. the indices '10,11,12,15,23,24' will result in the [DataRangeSet](T_Ranorex_Core_Testing_DataRangeSet.md) '10-12,15,23-24'. |
| | [TryParse](M_Ranorex_Core_Testing_DataRangeSet_TryParse.md) | Tries to parse a new [DataRangeSet](T_Ranorex_Core_Testing_DataRangeSet.md) from a given string. This method never throws an exception. |

 Top See Also 
#### Reference
 DataRangeSet Class Ranorex.Core.Testing Namespace