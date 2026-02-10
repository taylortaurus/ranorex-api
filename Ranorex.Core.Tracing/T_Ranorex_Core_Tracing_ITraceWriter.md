# ITraceWriter Interface

> **Summary:** Common interface for PerfTrace writers.


| | ITraceWriter Interface |
|---|---|

 
> **Summary:** Common interface for PerfTrace writers.
 Namespace: Ranorex.Core.Tracing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic interface ITraceWriter : IDisposablePublic Interface ITraceWriter
	Inherits IDisposable
```

 
The ITraceWriter type exposes the following members.
 Methods 
| | Name | Description |
|---|---|---|
| | [Dispose](https://docs.microsoft.com/dotnet/api/system.idisposable.dispose#System_IDisposable_Dispose) | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. (Inherited from [IDisposable](https://docs.microsoft.com/dotnet/api/system.idisposable).) |
| | [Initialize](M_Ranorex_Core_Tracing_ITraceWriter_Initialize.md) | One-time lazy setup of the writer. |
| | [TraceInput](M_Ranorex_Core_Tracing_ITraceWriter_TraceInput.md) | Trace input action information. |
| | [TraceMisc](M_Ranorex_Core_Tracing_ITraceWriter_TraceMisc.md) | Trace misc action. |
| | [TraceRepoEntry](M_Ranorex_Core_Tracing_ITraceWriter_TraceRepoEntry.md) | Trace repository timing information. |

 Top See Also 
#### Reference
 Ranorex.Core.Tracing Namespace