# WebElement.GetStyle Method

> **Summary:** Retrieves a CSS style attribute from an element (by name).


| | WebElementGetStyle Method |
|---|---|

 
> **Summary:** Retrieves a CSS style attribute from an element (by name).
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Web (in Ranorex.Plugin.Web.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual string GetStyle(
	string name
)Public Overridable Function GetStyle ( 
	name As String
) As String
```

 
#### Parameters
 name Type: System String 
 The name of the style. 
#### Return Value
 Type: String 
 The value of the CSS style attribute. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 WebElement Class Ranorex Namespace