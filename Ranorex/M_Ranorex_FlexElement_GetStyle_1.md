# FlexElement.GetStyle Method (String, String)

> **Summary:** Gets the string value of the specified UIComponent style.


| | FlexElementGetStyle Method (String, String) |
|---|---|

 
> **Summary:** Gets the string value of the specified UIComponent style.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Flex (in Ranorex.Plugin.Flex.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual string GetStyle(
	string name,
	string propertyname
)Public Overridable Function GetStyle ( 
	name As String,
	propertyname As String
) As String
```

 
#### Parameters
 name Type: System String 
 The name of the style. propertyname Type: System String 
 The name of the sub-property, can be null. 
#### Return Value
 Type: String 
 The contents of the requested style. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 FlexElement Class GetStyle Overload Ranorex Namespace