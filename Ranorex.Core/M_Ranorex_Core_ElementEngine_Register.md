# ElementEngine.Register Method (Capability)

> **Summary:** Registers a capability with the element engine.


| | ElementEngineRegister Method (Capability) |
|---|---|

 
> **Summary:** Registers a capability with the element engine.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void Register(
	Capability capability
)Public Sub Register ( 
	capability As Capability
)
```

 
#### Parameters
 capability Type: Ranorex.Core Capability 
 The capability to register. Exceptions 
| Exception | Condition |
|---|---|
| [RanorexCoreException](T_Ranorex_Core_RanorexCoreException.md) | If registering fails. |

 Remarks Note that the capability names must be unique. This should only be used by the PluginManager . See Also 
#### Reference
 ElementEngine Class Register Overload Ranorex.Core Namespace