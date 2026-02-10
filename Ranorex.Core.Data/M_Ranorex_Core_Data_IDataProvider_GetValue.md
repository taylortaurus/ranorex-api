# IDataProvider.GetValue Method

> **Summary:** Gets the value of the specified variable.


| | IDataProviderGetValue Method |
|---|---|

 
> **Summary:** Gets the value of the specified variable.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopystring GetValue(
	CaseInsensitiveString variableName
)Function GetValue ( 
	variableName As CaseInsensitiveString
) As String
```

 
#### Parameters
 variableName Type: CaseInsensitiveString 
 The name of the variable. 
#### Return Value
 Type: String 
 The value of the variable, or null if the variable does not exist. See Also 
#### Reference
 IDataProvider Interface Ranorex.Core.Data Namespace