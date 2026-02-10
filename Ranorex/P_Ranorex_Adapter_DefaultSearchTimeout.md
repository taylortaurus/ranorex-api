# Adapter.DefaultSearchTimeout Property

> **Summary:** The timeout used when adapters are searched by assigning a path to an adapter variable (implicit cast operator).


| | AdapterDefaultSearchTimeout Property |
|---|---|

 
> **Summary:** The timeout used when adapters are searched by assigning a path to an adapter variable (implicit cast operator).
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Duration DefaultSearchTimeout { get; set; }Public Shared Property DefaultSearchTimeout As Duration
	Get
	Set
```

 
#### Property Value
 Type: Duration Remarks This property is equivalent to DefaultSearchTimeout . Examples The timeout value set to this property is used for searching when implicitly casting a path (in its string representation) to an adapter variable: 
```csharp
CopyButton button = "pathToButton";
```

 See Also 
#### Reference
 Adapter Class Ranorex Namespace