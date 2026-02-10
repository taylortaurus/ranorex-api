# AndroidApp.EnableWifi Method

> **Summary:** Enable or disable network interface of the device. Give a optional time to switch back to the initial state.


| | AndroidAppEnableWifi Method |
|---|---|

 
> **Summary:** Enable or disable network interface of the device. Give a optional time to switch back to the initial state.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Mobile (in Ranorex.Plugin.Mobile.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual void EnableWifi(
	bool enabled,
	int forMilliseconds
)Public Overridable Sub EnableWifi ( 
	enabled As Boolean,
	forMilliseconds As Integer
)
```

 
#### Parameters
 enabled Type: System Boolean 
 Enables or disables the network interface. forMilliseconds Type: System Int32 
 Give an optional time for the state change. Use -1 to indicate that the state switch should be permanent. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 AndroidApp Class Ranorex Namespace