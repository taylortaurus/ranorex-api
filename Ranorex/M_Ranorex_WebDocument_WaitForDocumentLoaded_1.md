# WebDocument.WaitForDocumentLoaded Method (Duration)

> **Summary:** Waits until the document is loaded or the timeout has expired.


| | WebDocumentWaitForDocumentLoaded Method (Duration) |
|---|---|

 
> **Summary:** Waits until the document is loaded or the timeout has expired.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Web (in Ranorex.Plugin.Web.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void WaitForDocumentLoaded(
	Duration timeout
)Public Sub WaitForDocumentLoaded ( 
	timeout As Duration
)
```

 
#### Parameters
 timeout Type: Ranorex Duration 
 Specifies the maximum time to wait for the document to be loaded. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | If the timeout is negative. |
| [RanorexException](T_Ranorex_RanorexException.md) | If the specified timeout expired before the document is loaded. |

 See Also 
#### Reference
 WebDocument Class WaitForDocumentLoaded Overload Ranorex Namespace