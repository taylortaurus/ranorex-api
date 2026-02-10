# RxPath.TryCreate Method

> **Summary:** Tries to create an RxPath instance.


| | RxPathTryCreate Method |
|---|---|

 
> **Summary:** Tries to create an [RxPath](T_Ranorex_Core_RxPath.md) instance.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool TryCreate(
	string path,
	out RxPath rxPath
)Public Shared Function TryCreate ( 
	path As String,
	<OutAttribute> ByRef rxPath As RxPath
) As Boolean
```

 
#### Parameters
 path Type: System String 
 The path to be represented by the rxPath instance. rxPath Type: Ranorex.Core RxPath 
 When this method returns, contains the created RxPath instance or a null reference if creating the RxPath failed. 
#### Return Value
 Type: Boolean 
 true if creating the RxPath instance succeeded, otherwise false . See Also 
#### Reference
 RxPath Class Ranorex.Core Namespace