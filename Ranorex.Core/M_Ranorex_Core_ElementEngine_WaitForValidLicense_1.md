# ElementEngine.WaitForValidLicense Method (Duration, Duration)

> **Summary:** Waits for valid license to become available.


| | ElementEngineWaitForValidLicense Method (Duration, Duration) |
|---|---|

 
> **Summary:** Waits for valid license to become available.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool WaitForValidLicense(
	Duration timeout,
	Duration checkInterval
)Public Shared Function WaitForValidLicense ( 
	timeout As Duration,
	checkInterval As Duration
) As Boolean
```

 
#### Parameters
 timeout Type: Ranorex Duration 
 The maximum time the method should wait for a license to become available. checkInterval Type: Ranorex Duration 
 The interval between individual checks for a valid license to become available. 
#### Return Value
 Type: Boolean 
 true if a valid license becomes available within the timeout; false otherwise. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | If timeout is or checkInterval is negative. |

 Remarks This method works both with floating and node-locked licenses being configured on the local machine. If no license is configured, this method will instantly return whether the evaluation period is still valid (the evaluation dialog will be displayed, when the Instance property is first accessed). 
No dialogs or error messages will be shown by this method.
 See Also 
#### Reference
 ElementEngine Class WaitForValidLicense Overload Ranorex.Core Namespace