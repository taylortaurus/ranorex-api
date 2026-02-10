# IAdapter.FindChild(T) Method

> **Summary:** Finds an immediate child element of the given capability adapter type.


| | IAdapterFindChildT Method |
|---|---|

 
> **Summary:** Finds an immediate child element of the given capability adapter type.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyT FindChild<T>()
where T : Adapter
Function FindChild(Of T As Adapter) As T
```

 
#### Type Parameters
 T The adapter type to use. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: T 
 The matching element adapter. Exceptions 
| Exception | Condition |
|---|---|
| [ElementNotFoundException](../Ranorex/T_Ranorex_ElementNotFoundException.md) | If no element is found. |

 See Also 
#### Reference
 IAdapter Interface FindChild Overload Ranorex.Core Namespace