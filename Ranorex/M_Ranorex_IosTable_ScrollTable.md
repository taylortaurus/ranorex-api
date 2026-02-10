# IosTable.ScrollTable Method

> **Summary:** Scrolls a table so that the given section and row will be the first visible item in the table.


| | IosTableScrollTable Method |
|---|---|

 
> **Summary:** Scrolls a table so that the given section and row will be the first visible item in the table.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Mobile (in Ranorex.Plugin.Mobile.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual void ScrollTable(
	int Section,
	int row
)Public Overridable Sub ScrollTable ( 
	Section As Integer,
	row As Integer
)
```

 
#### Parameters
 Section Type: System Int32 
 The index of a table section. row Type: System Int32 
 The row to that shall be scrolled to. See Apple's documentation on UITable class for more information. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 IosTable Class Ranorex Namespace