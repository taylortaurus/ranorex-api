# FlexElement.GetPropertyValue Method (String, String)

> **Summary:** Gets the string value of the specified UIComponent property.


| | FlexElementGetPropertyValue Method (String, String) |
|---|---|

 
> **Summary:** Gets the string value of the specified UIComponent property.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Flex (in Ranorex.Plugin.Flex.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual string GetPropertyValue(
	string name,
	string propertyname
)Public Overridable Function GetPropertyValue ( 
	name As String,
	propertyname As String
) As String
```

 
#### Parameters
 name Type: System String 
 The name of the property. propertyname Type: System String 
 The name of the sub-property, can be null. 
#### Return Value
 Type: String 
 The value of the property. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 FlexElement Class GetPropertyValue Overload Ranorex Namespace