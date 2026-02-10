# JavaElement.InvokeMethod Method (String, Object[])

> **Summary:** Invokes a public method on the remote Java object represented by this Element.


| | JavaElementInvokeMethod Method (String, Object) |
|---|---|

 
> **Summary:** Invokes a public method on the remote Java object represented by this Element.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Java (in Ranorex.Plugin.Java.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Object InvokeMethod(
	string methodName,
	params Object[] args
)Public Function InvokeMethod ( 
	methodName As String,
	ParamArray args As Object()
) As Object
```

 
#### Parameters
 methodName Type: System String 
 The name of method to invoke. args Type: System Object 
 A list of method arguments. (Supports string,int,long,bool,null). 
#### Return Value
 Type: Object 
 The value returned by the method or null if method has "void" return type. See Also 
#### Reference
 JavaElement Class InvokeMethod Overload Ranorex Namespace