# Adapter.Find Method (RxPath, Duration)

> **Summary:** Applies a Ranorex Path to the adapter, returning all elements which match the path.


| | AdapterFind Method (RxPath, Duration) |
|---|---|

 
> **Summary:** Applies a Ranorex Path to the adapter, returning all elements which match the path.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic IList<Element> Find(
	RxPath path,
	Duration timeout
)Public Function Find ( 
	path As RxPath,
	timeout As Duration
) As IList(Of Element)
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The RxPath to apply. timeout Type: Ranorex Duration 
 The time to keep looking for at least one element matching the path. 
#### Return Value
 Type: IList Element 
 The result list of the path. 
#### Implements
 IAdapter Find(RxPath, Duration) 
 See Also 
#### Reference
 Adapter Class Find Overload Ranorex Namespace