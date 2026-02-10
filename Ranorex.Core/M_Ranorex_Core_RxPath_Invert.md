# RxPath.Invert Method

> **Summary:** Inverts the specified path.


| | RxPathInvert Method |
|---|---|

 
> **Summary:** Inverts the specified path.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static RxPath Invert(
	RxPath path
)Public Shared Function Invert ( 
	path As RxPath
) As RxPath
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The path to invert. 
#### Return Value
 Type: RxPath 
 The inverted path. Remarks Inverse path work like that: A = B.Find(P) results in B = A.Find(P^-1) See Also 
#### Reference
 RxPath Class Ranorex.Core Namespace