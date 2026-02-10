# RxPath.DefaultSearchTimeout Property

> **Summary:** The timeout used when elements are searched by assigning a path to an element variable (implicit cast operator).


| | RxPathDefaultSearchTimeout Property |
|---|---|

 
> **Summary:** The timeout used when elements are searched by assigning a path to an element variable (implicit cast operator).
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Duration DefaultSearchTimeout { get; set; }Public Shared Property DefaultSearchTimeout As Duration
	Get
	Set
```

 
#### Property Value
 Type: Duration Remarks This property is equivalent to DefaultSearchTimeout . Examples The timeout value set to this property is used for searching when implicitly casting a path (in its string representation) to an element variable: 
```csharp
CopyElement elem = "pathToElem";
```

 See Also 
#### Reference
 RxPath Class Ranorex.Core Namespace