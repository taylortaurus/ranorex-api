# SqlDataConnector.GetFactory Method

> **Summary:** Gets a factory object for the named data provider.


| | SqlDataConnectorGetFactory Method |
|---|---|

 
> **Summary:** Gets a factory object for the named data provider.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static DbProviderFactory GetFactory(
	string name
)Public Shared Function GetFactory ( 
	name As String
) As DbProviderFactory
```

 
#### Parameters
 name Type: System String 
 The name of the data provider. 
#### Return Value
 Type: DbProviderFactory 
 A factory that can be used to create data providers of the specified name. See Also 
#### Reference
 SqlDataConnector Class Ranorex.Core.Data Namespace