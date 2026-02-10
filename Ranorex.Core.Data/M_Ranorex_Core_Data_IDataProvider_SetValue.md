# IDataProvider.SetValue Method

> **Summary:** Sets the value of the specified variable.


| | IDataProviderSetValue Method |
|---|---|

 
> **Summary:** Sets the value of the specified variable.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyvoid SetValue(
	CaseInsensitiveString variableName,
	string value
)Sub SetValue ( 
	variableName As CaseInsensitiveString,
	value As String
)
```

 
#### Parameters
 variableName Type: CaseInsensitiveString 
 The name of the variable. value Type: System String 
 The value to set the variable to. Exceptions 
| Exception | Condition |
|---|---|
| [NotSupportedException](https://docs.microsoft.com/dotnet/api/system.notsupportedexception) | If setting variable values is not supported by the data provider. |
| [DataException](T_Ranorex_Core_Data_DataException.md) | If setting the variable value fails for any other reason, e.g. if the variable does not exist. |

 See Also 
#### Reference
 IDataProvider Interface Ranorex.Core.Data Namespace