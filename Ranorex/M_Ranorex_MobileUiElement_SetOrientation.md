# MobileUiElement.SetOrientation Method

> **Summary:** Sets the device orientation.


| | MobileUiElementSetOrientation Method |
|---|---|

 
> **Summary:** Sets the device orientation.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Mobile (in Ranorex.Plugin.Mobile.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual void SetOrientation(
	DeviceOrientation DeviceOrientation
)Public Overridable Sub SetOrientation ( 
	DeviceOrientation As DeviceOrientation
)
```

 
#### Parameters
 DeviceOrientation Type: DeviceOrientation 
 The orientation of the device. Possible values are 'Portrait', 'PortraitUpsideDown', 'LandscapeLeft', 'LandscapeRight', 'FaceUp' and 'FaceDown'. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 MobileUiElement Class Ranorex Namespace