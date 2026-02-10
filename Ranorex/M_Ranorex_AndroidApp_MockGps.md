# AndroidApp.MockGps Method

> **Summary:** Sets the GPS location to a specific latitude and longitude. Please enable (Settings -> Developer options) "Allow mock locations" and enable (Settings -> Location access) "GPS satellites" and disable "WiFi location".


| | AndroidAppMockGps Method |
|---|---|

 
> **Summary:** Sets the GPS location to a specific latitude and longitude. Please enable (Settings -> Developer options) "Allow mock locations" and enable (Settings -> Location access) "GPS satellites" and disable "WiFi location".
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Mobile (in Ranorex.Plugin.Mobile.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual void MockGps(
	double latitude,
	double longitude
)Public Overridable Sub MockGps ( 
	latitude As Double,
	longitude As Double
)
```

 
#### Parameters
 latitude Type: System Double 
 Latitude in decimal format. longitude Type: System Double 
 Longitude in decimal format. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 AndroidApp Class Ranorex Namespace