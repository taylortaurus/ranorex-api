# IElement.InvokeActionWithText Method

> **Summary:** Invokes an action on the element.


| | IElementInvokeActionWithText Method |
|---|---|

 
> **Summary:** Invokes an action on the element.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyObject InvokeActionWithText(
	string name,
	params string[] args
)Function InvokeActionWithText ( 
	name As String,
	ParamArray args As String()
) As Object
```

 
#### Parameters
 name Type: System String 
 The name of the action to invoke. args Type: System String 
 The list of parameters for the action, as strings. 
#### Return Value
 Type: Object 
 The invocation result. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If name is null . |
| [ActionFailedException](../Ranorex/T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed, or argument type conversion failed. |

 Remarks The string values of the parameters are converted to the types defined by the ActionDescriptor . See Also 
#### Reference
 IElement Interface Ranorex.Core Namespace