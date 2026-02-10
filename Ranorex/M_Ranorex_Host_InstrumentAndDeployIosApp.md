# Host.InstrumentAndDeployIosApp Method

> **Summary:** Instrument and deploy an iOS app.


| | HostInstrumentAndDeployIosApp Method |
|---|---|

 
> **Summary:** Instrument and deploy an iOS app.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void InstrumentAndDeployIosApp(
	string device,
	string archivePath,
	string appId,
	InstrumentIpaOptions options
)Public Sub InstrumentAndDeployIosApp ( 
	device As String,
	archivePath As String,
	appId As String,
	options As InstrumentIpaOptions
)
```

 
#### Parameters
 device Type: System String 
 The device name archivePath Type: System String 
 Path to the app archive (*.ipa) appId Type: System String 
 The application id e.g. (ranorex.RxBrowser) options Type: InstrumentIpaOptions 
 Advanced instrumentation options. InstrumentIpaOptions for more information what the specific options are. See Also 
#### Reference
 Host Class Ranorex Namespace