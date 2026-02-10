# IHost.CloseApplication Method (Element, Duration)

> **Summary:** Closes an application or web page which contains the specified element. If the application does not react to the close request within the specified grace period, the application process is killed.


| | IHostCloseApplication Method (Element, Duration) |
|---|---|

 
> **Summary:** Closes an application or web page which contains the specified element. If the application does not react to the close request within the specified grace period, the application process is killed.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopybool CloseApplication(
	Element containedElement,
	Duration gracePeriod
)Function CloseApplication ( 
	containedElement As Element,
	gracePeriod As Duration
) As Boolean
```

 
#### Parameters
 containedElement Type: Ranorex.Core Element 
 The element whose parent application to close. gracePeriod Type: Ranorex Duration 
 A grace period before the process is killed (does not apply to mobile apps). 
#### Return Value
 Type: Boolean 
 Returns true if the application has closed within the grace period, otherwise false . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | If gracePeriod is negative. |

 Remarks Setting the grace period to zero causes the application's process not to be killed. See Also 
#### Reference
 IHost Interface CloseApplication Overload Ranorex.Core Namespace