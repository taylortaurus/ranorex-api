# DataContext Class

> **Summary:** Provides a context to enumerate through data from cascaded sources.


| | DataContext Class |
|---|---|

 
> **Summary:** Provides a context to enumerate through data from cascaded sources.
 Inheritance Hierarchy System Object 
 Ranorex.Core.Data DataContext 
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class DataContext : IDataContextPublic Class DataContext
	Implements IDataContext
```

 
The DataContext type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [DataContext](M_Ranorex_Core_Data_DataContext__ctor.md) | Initializes a new instance of the DataContext class. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [AvailableDataColumnNames](P_Ranorex_Core_Data_DataContext_AvailableDataColumnNames.md) | Gets a list of available data column names. |
| | [CurrentRow](P_Ranorex_Core_Data_DataContext_CurrentRow.md) | Gets the row the data context is currently positioned at. |
| | [CurrentRowIndex](P_Ranorex_Core_Data_DataContext_CurrentRowIndex.md) | Gets the index of the current row. |
| | [EffectiveRow](P_Ranorex_Core_Data_DataContext_EffectiveRow.md) | Gets the effective row the context is currently positioned at, that is the [CurrentRow](P_Ranorex_Core_Data_DataContext_CurrentRow.md) of this context concatenated with the current rows of all ancestor contexts. |
| | [Item](P_Ranorex_Core_Data_DataContext_Item.md) | Gets the value from the specified variable name. |
| | [ParameterMasks](P_Ranorex_Core_Data_DataContext_ParameterMasks.md) | |
| | [Parameters](P_Ranorex_Core_Data_DataContext_Parameters.md) | Gets the parameters set for this context. |
| | [Parent](P_Ranorex_Core_Data_DataContext_Parent.md) | Gets or sets the parent data context. |
| | [Source](P_Ranorex_Core_Data_DataContext_Source.md) | Gets or sets the data source associated with this context. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [ClearData](M_Ranorex_Core_Data_DataContext_ClearData.md) | Clears the data from the data [Source](P_Ranorex_Core_Data_DataContext_Source.md) associated with this context. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Get(IDataBindingInfo)](M_Ranorex_Core_Data_DataContext_Get.md) | Gets the data value for the specified data binding info |
| | [Get(String)](M_Ranorex_Core_Data_DataContext_Get_1.md) | Gets the data value for the specified variable name. |
| | [GetDataRangeInvalidString(Int32, Int32)](M_Ranorex_Core_Data_DataContext_GetDataRangeInvalidString.md) | Checks if the data range is valid and returns an error message (using one-based indexing) if it is not. |
| | [GetDataRangeInvalidString(Int32, Int32, Boolean)](M_Ranorex_Core_Data_DataContext_GetDataRangeInvalidString_1.md) | Checks if the data range is valid and returns an error message if it is not. |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Next ](M_Ranorex_Core_Data_DataContext_Next.md) | Advances the context and its ancestors to the next data row. |
| | [Next(Boolean)](M_Ranorex_Core_Data_DataContext_Next_1.md) | Advances the context to the next data row. |
| | [ReloadData ](M_Ranorex_Core_Data_DataContext_ReloadData.md) | Reloads the data from the data [Source](P_Ranorex_Core_Data_DataContext_Source.md) associated with this context and reloads data in ancestor contexts, too. |
| | [ReloadData(Boolean)](M_Ranorex_Core_Data_DataContext_ReloadData_1.md) | Reloads the data from the data [Source](P_Ranorex_Core_Data_DataContext_Source.md) associated with this context and optionally reloads data in ancestor contexts, too. |
| | [RemoveParameter](M_Ranorex_Core_Data_DataContext_RemoveParameter.md) | Removes the parameter with the specified name from this context. |
| | [Reset ](M_Ranorex_Core_Data_DataContext_Reset.md) | Resets the data context, i.e. sets the context to its initial position which is before the first data row, and also its ancestors. |
| | [Reset(Boolean)](M_Ranorex_Core_Data_DataContext_Reset_1.md) | Resets the data context, i.e. sets the context to its initial position which is before the first data row, and optionally also its ancestors. |
| | [SetFullRange](M_Ranorex_Core_Data_DataContext_SetFullRange.md) | Instructs the data context to enumerate all rows in the data [Source](P_Ranorex_Core_Data_DataContext_Source.md). |
| | [SetParameter](M_Ranorex_Core_Data_DataContext_SetParameter.md) | Sets a parameter value for this context. |
| | [SetRange(DataRange)](M_Ranorex_Core_Data_DataContext_SetRange.md) | Sets the range of rows in the data [Source](P_Ranorex_Core_Data_DataContext_Source.md) that should be enumerated. |
| | [SetRange(Int32, Int32)](M_Ranorex_Core_Data_DataContext_SetRange_1.md) | Sets the range of rows in the data [Source](P_Ranorex_Core_Data_DataContext_Source.md) that should be enumerated. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core.Data Namespace