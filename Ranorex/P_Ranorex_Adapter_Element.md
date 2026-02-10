# Adapter.Element Property

> **Summary:** The element associated with this adapter.


| | AdapterElement Property |
|---|---|

 
> **Summary:** The element associated with this adapter.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Element Element { get; protected set; }Public Property Element As Element
	Get
	Protected Set
```

 
#### Property Value
 Type: Element 
#### Implements
 IAdapter Element 
 Exceptions 
| Exception | Condition |
|---|---|
| [CapabilityNotSupportedException](T_Ranorex_CapabilityNotSupportedException.md) | If setting the value of this property and the element does not support the capabilities required by this adapter. |

 See Also 
#### Reference
 Adapter Class Ranorex Namespace