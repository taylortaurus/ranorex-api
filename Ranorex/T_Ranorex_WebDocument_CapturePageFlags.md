# WebDocument.CapturePageFlags Enumeration

> **Summary:** Flags controlling the detailed behavior of the screen-shot capture operation.


| | WebDocumentCapturePageFlags Enumeration |
|---|---|

 
> **Summary:** Flags controlling the detailed behavior of the screen-shot capture operation.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Web (in Ranorex.Plugin.Web.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[FlagsAttribute]
public enum CapturePageFlags<FlagsAttribute>
Public Enumeration CapturePageFlags
```

 Members 
| | Member name | Value | Description |
|---|---|---|---|
| | None | 0 | Website is captured "as is" by scrolling only. |
| | DisableCssTransitions | 1 | Temporarily disables all CSS transitions and animations before capturing screen-shot tiles. |
| | HidePositionFixed | 2 | Temporarily hides all CSS "position: fixed" elements before capturing screen-shot tiles, with the exception of the left upper tile at scroll position (0,0) |

 See Also 
#### Reference
 Ranorex Namespace