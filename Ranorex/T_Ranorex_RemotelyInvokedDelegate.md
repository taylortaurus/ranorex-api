# RemotelyInvokedDelegate Delegate

> **Summary:** Delegate for the InvokeRemotely(RemotelyInvokedDelegate) method with input data.


| | RemotelyInvokedDelegate Delegate |
|---|---|

 
> **Summary:** Delegate for the [InvokeRemotely(RemotelyInvokedDelegate)](M_Ranorex_Control_InvokeRemotely.md) method with input data.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.WinForms (in Ranorex.Plugin.WinForms.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic delegate Object RemotelyInvokedDelegate(
	Control control,
	Object inputData
)Public Delegate Function RemotelyInvokedDelegate ( 
	control As Control,
	inputData As Object
) As Object
```

 
#### Parameters
 control Type: System.Windows.Forms Control 
 The remote Control on which the InvokeRemotely(RemotelyInvokedDelegate) method is called. inputData Type: System Object 
 (Serializable) data as additional input for the delegate. 
#### Return Value
 Type: Object 
 A serializable object. See Also 
#### Reference
 Ranorex Namespace