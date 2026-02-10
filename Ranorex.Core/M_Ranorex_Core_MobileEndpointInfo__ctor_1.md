# MobileEndpointInfo Constructor (String, String, String, String, Int32, Int32)

> **Summary:** Creates a new MobileEndpointInfo.


| | MobileEndpointInfo Constructor (String, String, String, String, Int32, Int32) |
|---|---|

 
> **Summary:** Creates a new MobileEndpointInfo.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Plugin.Mobile (in Ranorex.Plugin.Mobile.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic MobileEndpointInfo(
	string name,
	string platform,
	string type,
	string address,
	int devicePort,
	int discoveryPort
)Public Sub New ( 
	name As String,
	platform As String,
	type As String,
	address As String,
	devicePort As Integer,
	discoveryPort As Integer
)
```

 
#### Parameters
 name Type: System String 
 Name of the endpoint. platform Type: System String 
 Platform of the endpoint. [Android, Ios] type Type: System String 
 Type of the endpoint. [USB, WLAN, Emulator] address Type: System String 
 Address of the endpoint. devicePort Type: System Int32 
 Device port of the endpoint. discoveryPort Type: System Int32 
 Discovery port of the endpoint. See Also 
#### Reference
 MobileEndpointInfo Class MobileEndpointInfo Overload Ranorex.Core Namespace