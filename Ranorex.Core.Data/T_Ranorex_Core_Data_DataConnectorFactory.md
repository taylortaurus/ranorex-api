# DataConnectorFactory Class

> **Summary:** Provides a generic way to create DataConnectors.


| | DataConnectorFactory Class |
|---|---|

 
> **Summary:** Provides a generic way to create [DataConnector](T_Ranorex_Core_Data_DataConnector.md)s.
 Inheritance Hierarchy System Object 
 Ranorex.Core.Data DataConnectorFactory 
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static class DataConnectorFactoryPublic NotInheritable Class DataConnectorFactory
```

 
The DataConnectorFactory type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [RegisteredDataSourceNames](P_Ranorex_Core_Data_DataConnectorFactory_RegisteredDataSourceNames.md) | Gets the registered data source names. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [CreateDataConnectorFromXmlNode](M_Ranorex_Core_Data_DataConnectorFactory_CreateDataConnectorFromXmlNode.md) | Creates a data source from the specified XML node. |
| | [RegisterDataConnectorType](M_Ranorex_Core_Data_DataConnectorFactory_RegisterDataConnectorType.md) | Registers the specified data source type with a delegate |
| | [UnregisterDataConnectorType](M_Ranorex_Core_Data_DataConnectorFactory_UnregisterDataConnectorType.md) | Unregisters the delegate which was registered under the specified name. |

 Top See Also 
#### Reference
 Ranorex.Core.Data Namespace