# DataConnectorFactory.UnregisterDataConnectorType Method

> **Summary:** Unregisters the delegate which was registered under the specified name.


| | DataConnectorFactoryUnregisterDataConnectorType Method |
|---|---|

 
> **Summary:** Unregisters the delegate which was registered under the specified name.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void UnregisterDataConnectorType(
	string name
)Public Shared Sub UnregisterDataConnectorType ( 
	name As String
)
```

 
#### Parameters
 name Type: System String 
 The name which was registered. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the name hasn't been registered before |

 See Also 
#### Reference
 DataConnectorFactory Class Ranorex.Core.Data Namespace