# Configuration.Get(T) Method

> **Summary:** Gets a configuration parameter by specifying a name and a target type.


| | ConfigurationGetT Method |
|---|---|

 
> **Summary:** Gets a configuration parameter by specifying a name and a target type.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic T Get<T>(
	string name
)
Public Function Get(Of T) ( 
	name As String
) As T
```

 
#### Parameters
 name Type: System String 
 The name of the configuration parameter. 
#### Type Parameters
 T The desired target type for the configuration parameter. 
#### Return Value
 Type: T 
 The current parameter value. See Also 
#### Reference
 Configuration Class Ranorex.Core Namespace