# RepoItemInfo.SearchTimeout Property

> **Summary:** Gets the search timeout of the associated repository item (relative to its parent folder).


| | RepoItemInfoSearchTimeout Property |
|---|---|

 
> **Summary:** Gets the search timeout of the associated repository item (relative to its parent folder).
 Namespace: Ranorex.Core.Repository 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Duration SearchTimeout { get; set; }Public Property SearchTimeout As Duration
	Get
	Set
```

 
#### Property Value
 Type: Duration Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | If value is negative. |

 See Also 
#### Reference
 RepoItemInfo Class Ranorex.Core.Repository Namespace