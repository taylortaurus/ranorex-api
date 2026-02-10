# JavaElement.GetPropertyValue Method

> **Summary:** Gets the property value of the specified Java object.


| | JavaElementGetPropertyValue Method |
|---|---|

 
> **Summary:** Gets the property value of the specified Java object.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Java (in Ranorex.Plugin.Java.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual Object GetPropertyValue(
	string name
)Public Overridable Function GetPropertyValue ( 
	name As String
) As Object
```

 
#### Parameters
 name Type: System String 
 The name of the property. 
#### Return Value
 Type: Object 
 The value of the property. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 JavaElement Class Ranorex Namespace