# RawText.CaptureString Method

> **Summary:** Tries to capture the raw text string content from the specified element.


| | RawTextCaptureString Method |
|---|---|

 
> **Summary:** Tries to capture the raw text string content from the specified element.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.RawText (in Ranorex.Plugin.RawText.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static string CaptureString(
	Element element
)Public Shared Function CaptureString ( 
	element As Element
) As String
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to capture the text from. The element must have the nativewindow capability. 
#### Return Value
 Type: String 
 The captured text string or null if the element does not support the nativewindow capability. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If element is a null reference. |
| [RanorexException](T_Ranorex_RanorexException.md) | If capturing the raw text fails, e.g. due to security restrictions. |

 See Also 
#### Reference
 RawText Class Ranorex Namespace