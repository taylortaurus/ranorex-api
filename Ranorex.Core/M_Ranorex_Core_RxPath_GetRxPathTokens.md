# RxPath.GetRxPathTokens Method

> **Summary:** Gets the tokens which form an RxPath.


| | RxPathGetRxPathTokens Method |
|---|---|

 
> **Summary:** Gets the tokens which form an RxPath.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static IList<RxPathToken> GetRxPathTokens(
	string queryPath,
	out bool syntaxOk,
	out string errorMessage,
	out int errorPosition
)Public Shared Function GetRxPathTokens ( 
	queryPath As String,
	<OutAttribute> ByRef syntaxOk As Boolean,
	<OutAttribute> ByRef errorMessage As String,
	<OutAttribute> ByRef errorPosition As Integer
) As IList(Of RxPathToken)
```

 
#### Parameters
 queryPath Type: System String 
 The query path. syntaxOk Type: System Boolean 
 Set to true if the sytnax of the RxPath is valid. errorMessage Type: System String 
 The error message (if there was a syntax error). errorPosition Type: System Int32 
 The error position (if there was a syntax error). 
#### Return Value
 Type: IList RxPathToken 
 A list of tokens. See Also 
#### Reference
 RxPath Class Ranorex.Core Namespace