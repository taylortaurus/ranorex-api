# ISelfHighlight Interface

> **Summary:** FlavorElements implementing this interface will be treated as elements that know how they can highlight them self and thereby will not be highlighted by Ranorex's standard highlight mechanism. This is primarily required for elements that do not reside on the machine the test runner is executed on because in such cases special handling (e.g. network commands) are required.


| | ISelfHighlight Interface |
|---|---|

 
> **Summary:** FlavorElements implementing this interface will be treated as elements that know how they can highlight them self and thereby will not be highlighted by Ranorex's standard highlight mechanism. This is primarily required for elements that do not reside on the machine the test runner is executed on because in such cases special handling (e.g. network commands) are required.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic interface ISelfHighlightPublic Interface ISelfHighlight
```

 
The ISelfHighlight type exposes the following members.
 Methods 
| | Name | Description |
|---|---|---|
| | [Highlight](M_Ranorex_Core_ISelfHighlight_Highlight.md) | Highlights the element for the specified amount of time. The implementation should be asynchronous. |

 Top See Also 
#### Reference
 Ranorex.Core Namespace