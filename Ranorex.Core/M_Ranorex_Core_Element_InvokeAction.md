# Element.InvokeAction Method

> **Summary:** Invokes an action on the element.


| | ElementInvokeAction Method |
|---|---|

 
> **Summary:** Invokes an action on the element.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Object InvokeAction(
	string name,
	params Object[] args
)Public Function InvokeAction ( 
	name As String,
	ParamArray args As Object()
) As Object
```

 
#### Parameters
 name Type: System String 
 The name of the action to invoke. args Type: System Object 
 The list of parameters for the action. 
#### Return Value
 Type: Object 
 The invocation result. 
#### Implements
 IElement InvokeAction(String, Object ) 
 Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If name is null . |
| [ActionFailedException](../Ranorex/T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 Remarks The types of the parameters and return value are as defined by the ActionDescriptor . See Also 
#### Reference
 Element Class Ranorex.Core Namespace