# DataConnectorFactory.RegisterDataConnectorType Method

> **Summary:** Registers the specified data source type with a delegate


| | DataConnectorFactoryRegisterDataConnectorType Method |
|---|---|

 
> **Summary:** Registers the specified data source type with a delegate
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void RegisterDataConnectorType(
	string name,
	DataConnectorFactoryCreateDataSource del
)Public Shared Sub RegisterDataConnectorType ( 
	name As String,
	del As DataConnectorFactoryCreateDataSource
)
```

 
#### Parameters
 name Type: System String 
 The name del Type: Ranorex.Core.Data DataConnectorFactory CreateDataSource 
 The delegate for the name See Also 
#### Reference
 DataConnectorFactory Class Ranorex.Core.Data Namespace