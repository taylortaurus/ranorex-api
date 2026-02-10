# ElementSnapshot.SaveToFile Method

> **Summary:** Saves the snapshot to a file.


| | ElementSnapshotSaveToFile Method |
|---|---|

 
> **Summary:** Saves the snapshot to a file.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void SaveToFile(
	string fileName,
	bool compress = true
)Public Sub SaveToFile ( 
	fileName As String,
	Optional compress As Boolean = true
)
```

 
#### Parameters
 fileName Type: System String 
 The file (optionally including a path) to save the snapshot to. compress (Optional) Type: System Boolean 
 Specifies whether to compress the snapshot (default: true). Exceptions 
| Exception | Condition |
|---|---|
| [RanorexException](../Ranorex/T_Ranorex_RanorexException.md) | If saving the snapshot fails. |

 Remarks It is recommended to use the file extension "rxsnp" for the fileName to allow for maximal interoperability with Ranorex tools. See Also 
#### Reference
 ElementSnapshot Class Ranorex.Core Namespace