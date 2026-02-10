# ElementEngine.IsLicensed Property

> **Summary:** Gets a value indicating whether a valid Ranorex license has already been acquired for this process.


| | ElementEngineIsLicensed Property |
|---|---|

 
> **Summary:** Gets a value indicating whether a valid Ranorex license has already been acquired for this process.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool IsLicensed { get; }Public Shared ReadOnly Property IsLicensed As Boolean
	Get
```

 
#### Property Value
 Type: Boolean 
 true if a valid Ranorex license has already been acquired; otherwise, false . Remarks This method will return false if no node-locked license is installed and no floating license was yet acquired by this process, even if the trial period is not yet over. See Also 
#### Reference
 ElementEngine Class Ranorex.Core Namespace