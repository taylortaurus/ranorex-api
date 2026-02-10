# WebDriver.StartBrowser Method

> **Summary:** Starts a browser on the endpoint.


| | WebDriverStartBrowser Method |
|---|---|

 
> **Summary:** Starts a browser on the endpoint.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.WebDriver (in Ranorex.Plugin.WebDriver.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual string StartBrowser(
	string Browser,
	string Url
)Public Overridable Function StartBrowser ( 
	Browser As String,
	Url As String
) As String
```

 
#### Parameters
 Browser Type: System String 
 The name of the bowser to start e.g. 'Chrome'. Url Type: System String 
 The URL the browser should display. 
#### Return Value
 Type: String 
 'Success' if the browser is started successfully. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 WebDriver Class Ranorex Namespace