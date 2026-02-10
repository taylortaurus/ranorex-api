# ElementSnapshot.CreateFromFile Method

> **Summary:** Load a snapshot from a file and create an instance for it.


| | ElementSnapshotCreateFromFile Method |
|---|---|

 
> **Summary:** Load a snapshot from a file and create an instance for it.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static ElementSnapshot CreateFromFile(
	string fileName
)Public Shared Function CreateFromFile ( 
	fileName As String
) As ElementSnapshot
```

 
#### Parameters
 fileName Type: System String 
 The file (optionally including a path) to load the snapshot from. 
#### Return Value
 Type: ElementSnapshot 
 The newly created instance loaded from the specified file. Exceptions 
| Exception | Condition |
|---|---|
| [RanorexException](../Ranorex/T_Ranorex_RanorexException.md) | If loading the snapshot fails. |

 Remarks The snapshot contained in the specified file can both be compressed or non-compressed. See Also 
#### Reference
 ElementSnapshot Class Ranorex.Core Namespace