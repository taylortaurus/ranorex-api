# RxPath.IsSimilar Method

> **Summary:** Determines whether two paths are similar. Per definition, paths are similar if they could yield an intersecting set of result elements.


| | RxPathIsSimilar Method |
|---|---|

 
> **Summary:** Determines whether two paths are similar. Per definition, paths are similar if they could yield an intersecting set of result elements.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool IsSimilar(
	RxPath a,
	RxPath b,
	out int warnCount,
	IDataProvider provider
)Public Shared Function IsSimilar ( 
	a As RxPath,
	b As RxPath,
	<OutAttribute> ByRef warnCount As Integer,
	provider As IDataProvider
) As Boolean
```

 
#### Parameters
 a Type: Ranorex.Core RxPath 
 The first path. b Type: Ranorex.Core RxPath 
 The second path. warnCount Type: System Int32 
 The warn count is set to the number of significant differences both paths have (but are not a contradiction per se). provider Type: Ranorex.Core.Data IDataProvider 
 The data provider to use to resolve variable values. 
#### Return Value
 Type: Boolean 
 true if the specified the paths are similar; otherwise, false . See Also 
#### Reference
 RxPath Class Ranorex.Core Namespace