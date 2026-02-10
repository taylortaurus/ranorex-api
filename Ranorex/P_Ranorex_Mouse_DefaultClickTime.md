# Mouse.DefaultClickTime Property

> **Summary:** Gets ors sets the default time of a mouse click, i.e. the time elapsed between the mouse button being pressed (Down event) and released again (Up event).


| | MouseDefaultClickTime Property |
|---|---|

 
> **Summary:** Gets ors sets the default time of a mouse click, i.e. the time elapsed between the mouse button being pressed ([Down](E_Ranorex_Mouse_Down.md) event) and released again ([Up](E_Ranorex_Mouse_Up.md) event).
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Duration DefaultClickTime { get; set; }Public Shared Property DefaultClickTime As Duration
	Get
	Set
```

 
#### Property Value
 Type: Duration Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | If the value is negative. |

 See Also 
#### Reference
 Mouse Class Ranorex Namespace