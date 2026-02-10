# SimpleDataProvider.GetValue Method

> **Summary:** Gets the value of the specified variable.


| | SimpleDataProviderGetValue Method |
|---|---|

 
> **Summary:** Gets the value of the specified variable.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic string GetValue(
	CaseInsensitiveString variableName
)Public Function GetValue ( 
	variableName As CaseInsensitiveString
) As String
```

 
#### Parameters
 variableName Type: CaseInsensitiveString 
 The name of the variable. 
#### Return Value
 Type: String 
 The value of the variable, or null if the variable does not exist. 
#### Implements
 IDataProvider GetValue(CaseInsensitiveString) 
 See Also 
#### Reference
 SimpleDataProvider Class Ranorex.Core.Data Namespace