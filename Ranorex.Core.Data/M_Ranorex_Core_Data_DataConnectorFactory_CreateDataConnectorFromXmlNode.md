# DataConnectorFactory.CreateDataConnectorFromXmlNode Method

> **Summary:** Creates a data source from the specified XML node.


| | DataConnectorFactoryCreateDataConnectorFromXmlNode Method |
|---|---|

 
> **Summary:** Creates a data source from the specified XML node.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static DataConnector CreateDataConnectorFromXmlNode(
	XmlNode node
)Public Shared Function CreateDataConnectorFromXmlNode ( 
	node As XmlNode
) As DataConnector
```

 
#### Parameters
 node Type: XmlNode 
 An XML node containing the definition of the source. 
#### Return Value
 Type: DataConnector 
 The created data source. Exceptions 
| Exception | Condition |
|---|---|
| [DataException](T_Ranorex_Core_Data_DataException.md) | If the type of source is unknown. |

 See Also 
#### Reference
 DataConnectorFactory Class Ranorex.Core.Data Namespace