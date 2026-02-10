# DataConnectorFactory.CreateDataSource Delegate

> **Summary:** A method creating a data source from an XML structure.


| | DataConnectorFactoryCreateDataSource Delegate |
|---|---|

 
> **Summary:** A method creating a data source from an XML structure.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic delegate DataConnector CreateDataSource(
	XmlNode node
)Public Delegate Function CreateDataSource ( 
	node As XmlNode
) As DataConnector
```

 
#### Parameters
 node Type: XmlNode 
 The root node of the XML structure. 
#### Return Value
 Type: DataConnector 
 The created data source. See Also 
#### Reference
 Ranorex.Core.Data Namespace