# IAdapter.Find Method (RxPath, Duration)

> **Summary:** Applies a Ranorex Path to the adapter, returning instances of a specific adapter type (e.g. Role or Capability).


| | IAdapterFind Method (RxPath, Duration) |
|---|---|

 
> **Summary:** Applies a Ranorex Path to the adapter, returning instances of a specific adapter type (e.g. Role or Capability).
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyIList<Element> Find(
	RxPath path,
	Duration timeout
)Function Find ( 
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
 The result list of the path. See Also 
#### Reference
 IAdapter Interface Find Overload Ranorex.Core Namespace