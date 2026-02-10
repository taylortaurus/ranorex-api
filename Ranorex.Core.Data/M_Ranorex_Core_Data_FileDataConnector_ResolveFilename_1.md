# FileDataConnector.ResolveFilename Method (String, Boolean)

> **Summary:** Resolves the specified file name taking relative paths into account.


| | FileDataConnectorResolveFilename Method (String, Boolean) |
|---|---|

 
> **Summary:** Resolves the specified file name taking relative paths into account.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static string ResolveFilename(
	string fileName,
	bool useNameFallback
)Public Shared Function ResolveFilename ( 
	fileName As String,
	useNameFallback As Boolean
) As String
```

 
#### Parameters
 fileName Type: System String 
 The (relative) name of a file. useNameFallback Type: System Boolean 
 if set to true [use name fallback]. 
#### Return Value
 Type: String 
 The resolved file name. See Also 
#### Reference
 FileDataConnector Class ResolveFilename Overload Ranorex.Core.Data Namespace