# ElementEngine.Register Method (String, Type)

> **Summary:** Registers an adapter type for a given capability name with the element engine.


| | ElementEngineRegister Method (String, Type) |
|---|---|

 
> **Summary:** Registers an adapter type for a given capability name with the element engine.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void Register(
	string capabilityName,
	Type adapterType
)Public Sub Register ( 
	capabilityName As String,
	adapterType As Type
)
```

 
#### Parameters
 capabilityName Type: System String 
 The name of the capability for which the adapter is registered. adapterType Type: System Type 
 The type of the adapter to be registered. Exceptions 
| Exception | Condition |
|---|---|
| [RanorexCoreException](T_Ranorex_Core_RanorexCoreException.md) | If registering fails. |

 See Also 
#### Reference
 ElementEngine Class Register Overload Ranorex.Core Namespace