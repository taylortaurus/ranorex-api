# ElementEngine.Register Method (Flavor)

> **Summary:** Registers a new flavor with the element engine.


| | ElementEngineRegister Method (Flavor) |
|---|---|

 
> **Summary:** Registers a new flavor with the element engine.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void Register(
	Flavor flavor
)Public Sub Register ( 
	flavor As Flavor
)
```

 
#### Parameters
 flavor Type: Ranorex.Core Flavor 
 The flavor to register. Exceptions 
| Exception | Condition |
|---|---|
| [RanorexCoreException](T_Ranorex_Core_RanorexCoreException.md) | If registering fails. |

 Remarks Note that the flavor names must be unique. This should only be used by the PluginManager . See Also 
#### Reference
 ElementEngine Class Register Overload Ranorex.Core Namespace