# ActionDescriptor.CompareTo Method

> **Summary:** Compares the current descriptor with another descriptor.


| | ActionDescriptorCompareTo Method |
|---|---|

 
> **Summary:** Compares the current descriptor with another descriptor.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic override int CompareTo(
	Descriptor other
)Public Overrides Function CompareTo ( 
	other As Descriptor
) As Integer
```

 
#### Parameters
 other Type: Ranorex.Core Descriptor 
 A descriptor to compare with this descriptor. 
#### Return Value
 Type: Int32 
 A 32-bit signed integer that indicates the relative order of the objects being compared. The return value has the following meanings: 
| Value | Meaning |
|---|---|
| Less than zero | This object is less than the other parameter. |
| Zero | This object is equal to other . |
| Greater than zero | This object is greater than other . |

 
#### Implements
 IComparable T CompareTo(T) 
 See Also 
#### Reference
 ActionDescriptor Class Ranorex.Core Namespace