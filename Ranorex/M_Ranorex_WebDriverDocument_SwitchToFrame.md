# WebDriverDocument.SwitchToFrame Method

> **Summary:** Switches to an iFrame described by an XPath selector.


| | WebDriverDocumentSwitchToFrame Method |
|---|---|

 
> **Summary:** Switches to an iFrame described by an XPath selector.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.WebDriver (in Ranorex.Plugin.WebDriver.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual string SwitchToFrame(
	string Selector,
	string SelectorType
)Public Overridable Function SwitchToFrame ( 
	Selector As String,
	SelectorType As String
) As String
```

 
#### Parameters
 Selector Type: System String 
 The iFrame selector. SelectorType Type: System String 
 The type of the selector (Css, XPath, Name or Id). 
#### Return Value
 Type: String 
 'Success' if the frame is switched successfully. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 WebDriverDocument Class Ranorex Namespace