# ElementEngine.WaitForValidLicense Method

> **Summary:** Waits for valid license to become available.


| | ElementEngineWaitForValidLicense Method |
|---|---|

 
> **Summary:** Waits for valid license to become available.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void WaitForValidLicense()Public Shared Sub WaitForValidLicense
```

 Remarks This method works both with floating and node-locked licenses being configured on the local machine. If no license is configured, this method will instantly return whether the evaluation period is still valid (the evaluation dialog will be displayed, when the Instance property is first accessed). 
No dialogs or error messages will be shown by this method.
 See Also 
#### Reference
 ElementEngine Class WaitForValidLicense Overload Ranorex.Core Namespace