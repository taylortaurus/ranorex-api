# IDataContext Interface

> **Summary:** Provides an interface for a context to enumerate through data from cascaded sources.


| | IDataContext Interface |
|---|---|

 
> **Summary:** Provides an interface for a context to enumerate through data from cascaded sources.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic interface IDataContextPublic Interface IDataContext
```

 
The IDataContext type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [AvailableDataColumnNames](P_Ranorex_Core_Data_IDataContext_AvailableDataColumnNames.md) | Gets a list of available data column names. |
| | [CurrentRow](P_Ranorex_Core_Data_IDataContext_CurrentRow.md) | Gets the row the data context is currently positioned at. |
| | [CurrentRowIndex](P_Ranorex_Core_Data_IDataContext_CurrentRowIndex.md) | Gets the index of the current row. |
| | [EffectiveRow](P_Ranorex_Core_Data_IDataContext_EffectiveRow.md) | Gets the effective row the context is currently positioned at, that is the [CurrentRow](P_Ranorex_Core_Data_IDataContext_CurrentRow.md) of this context concatenated with the current rows of all ancestor contexts. |
| | [Item](P_Ranorex_Core_Data_IDataContext_Item.md) | Gets the value from the specified variable name. |
| | [Parameters](P_Ranorex_Core_Data_IDataContext_Parameters.md) | Gets the parameters set for this context. |
| | [Parent](P_Ranorex_Core_Data_IDataContext_Parent.md) | Gets or sets the parent data context. |
| | [Source](P_Ranorex_Core_Data_IDataContext_Source.md) | Gets or sets the data source associated with this context. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [ClearData](M_Ranorex_Core_Data_IDataContext_ClearData.md) | Clears the data from the data [Source](P_Ranorex_Core_Data_DataContext_Source.md) associated with this context. |
| | [Get(IDataBindingInfo)](M_Ranorex_Core_Data_IDataContext_Get.md) | Gets the data value for the specified data binding info |
| | [Get(String)](M_Ranorex_Core_Data_IDataContext_Get_1.md) | Gets the data value for the specified variable name. |
| | [GetDataRangeInvalidString(Int32, Int32)](M_Ranorex_Core_Data_IDataContext_GetDataRangeInvalidString.md) | Checks if the data range is valid and returns an error message (using one-based indexing) if it is not. |
| | [GetDataRangeInvalidString(Int32, Int32, Boolean)](M_Ranorex_Core_Data_IDataContext_GetDataRangeInvalidString_1.md) | Checks if the data range is valid and returns an error message if it is not. |
| | [Next ](M_Ranorex_Core_Data_IDataContext_Next.md) | Advances the context and its ancestors to the next data row. |
| | [Next(Boolean)](M_Ranorex_Core_Data_IDataContext_Next_1.md) | Advances the context to the next data row. |
| | [ReloadData ](M_Ranorex_Core_Data_IDataContext_ReloadData.md) | Reloads the data from the data [Source](P_Ranorex_Core_Data_DataContext_Source.md) associated with this context and reloads data in ancestor contexts, too. |
| | [ReloadData(Boolean)](M_Ranorex_Core_Data_IDataContext_ReloadData_1.md) | Reloads the data from the data [Source](P_Ranorex_Core_Data_DataContext_Source.md) associated with this context and optionally reloads data in ancestor contexts, too. |
| | [RemoveParameter](M_Ranorex_Core_Data_IDataContext_RemoveParameter.md) | Removes the parameter with the specified name from this context. |
| | [Reset ](M_Ranorex_Core_Data_IDataContext_Reset.md) | Resets the data context, i.e. sets the context to its initial position which is before the first data row, and also its ancestors. |
| | [Reset(Boolean)](M_Ranorex_Core_Data_IDataContext_Reset_1.md) | Resets the data context, i.e. sets the context to its initial position which is before the first data row, and optionally also its ancestors. |
| | [SetFullRange](M_Ranorex_Core_Data_IDataContext_SetFullRange.md) | Instructs the data context to enumerate all rows in the data [Source](P_Ranorex_Core_Data_DataContext_Source.md). |
| | [SetParameter](M_Ranorex_Core_Data_IDataContext_SetParameter.md) | Sets a parameter value for this context. |
| | [SetRange(DataRange)](M_Ranorex_Core_Data_IDataContext_SetRange.md) | Sets the range of rows in the data [Source](P_Ranorex_Core_Data_DataContext_Source.md) that should be enumerated. |
| | [SetRange(Int32, Int32)](M_Ranorex_Core_Data_IDataContext_SetRange_1.md) | Sets the range of rows in the data [Source](P_Ranorex_Core_Data_DataContext_Source.md) that should be enumerated. |

 Top See Also 
#### Reference
 Ranorex.Core.Data Namespace