# MobileDevice.StartApp Method

> **Summary:** Starts an app on the device.


| | MobileDeviceStartApp Method |
|---|---|

 
> **Summary:** Starts an app on the device.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Mobile (in Ranorex.Plugin.Mobile.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual string StartApp(
	string App,
	bool ResetInitialState
)Public Overridable Function StartApp ( 
	App As String,
	ResetInitialState As Boolean
) As String
```

 
#### Parameters
 App Type: System String 
 The package name of the application to start e.g. 'ranorex.services'. Use the FetchStartableApps command to get a list of valid values from the device. ResetInitialState Type: System Boolean 
 Indicates if the app should be restarted on launch or just brought to the foreground in case the app is already running. 
#### Return Value
 Type: String 
 The value that will be returned by the action invocation. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 MobileDevice Class Ranorex Namespace