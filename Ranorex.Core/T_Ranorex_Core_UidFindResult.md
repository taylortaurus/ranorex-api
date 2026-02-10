# UidFindResult Enumeration

> **Summary:** Represents the result status after searching for a unique id.


| | UidFindResult Enumeration |
|---|---|

 
> **Summary:** Represents the result status after searching for a unique id.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic enum UidFindResultPublic Enumeration UidFindResult
```

 Members 
| | Member name | Value | Description |
|---|---|---|---|
| | Found | 0 | An element was found for the given unique id. |
| | NotFound | 1 | No element was found for the given unique id. |
| | Failed | 2 | The underlying flavor implementation was not able to find something by unique id because of an internal error. |
| | NotSupported | 3 | The underlying flavor does not support search by unique id. (Default) |

 See Also 
#### Reference
 Ranorex.Core Namespace