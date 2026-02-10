# Configuration.PluginsConfig.Win32Config.EnableBitBridge Property

> **Summary:** Gets or sets a value indicating whether to enable the 32/64 bit bridge.


| | ConfigurationPluginsConfigWin32ConfigEnableBitBridge Property |
|---|---|

 
> **Summary:** Gets or sets a value indicating whether to enable the 32/64 bit bridge.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic bool EnableBitBridge { get; set; }Public Property EnableBitBridge As Boolean
	Get
	Set
```

 
#### Property Value
 Type: Boolean 
 true if the 32/64 bit bridge should be enabled; otherwise, false . Remarks Some functionality of the Win32 plugin is limited if a 32 bit process automates a 64 bit application (and vice versa). If the 32/64 bit bridge is enabled, the communication will transparently use a proxy process that has the same bit width as the automated application to provide the full functionality of the Win32 plugin. See Also 
#### Reference
 Configuration PluginsConfig Win32Config Class Ranorex.Core Namespace