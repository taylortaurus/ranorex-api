# Element.Find Method (RxPath, Duration)

> **Summary:** Applies a Ranorex Path to the element.


| | ElementFind Method (RxPath, Duration) |
|---|---|

 
> **Summary:** Applies a Ranorex Path to the element.
 Namespace: Ranorex.Core 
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
 The list of elements found for that path. 
#### Implements
 IElement Find(RxPath, Duration) 
 Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If path is null . |

 See Also 
#### Reference
 Element Class Find Overload Ranorex.Core Namespace