# ElementInfo Constructor (Element, RxPath, RxPath, Image, String, Guid)

> **Summary:** Initializes a new instance of the ElementInfo class.


| | ElementInfo Constructor (Element, RxPath, RxPath, Image, String, Guid) |
|---|---|

 
> **Summary:** Initializes a new instance of the [ElementInfo](T_Ranorex_Core_ElementInfo.md) class.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic ElementInfo(
	Element capturedElement,
	RxPath path,
	RxPath robustPath,
	Image screenshot,
	string sourceName,
	Guid id
)Public Sub New ( 
	capturedElement As Element,
	path As RxPath,
	robustPath As RxPath,
	screenshot As Image,
	sourceName As String,
	id As Guid
)
```

 
#### Parameters
 capturedElement Type: Ranorex.Core Element 
 A snapshot of an element. path Type: Ranorex.Core RxPath 
 The path of the element. robustPath Type: Ranorex.Core RxPath 
 The robust path of the element. screenshot Type: System.Drawing Image 
 An screenshot of the element's UI representation (can be null). sourceName Type: System String 
 A logical name of the source which created the element info. id Type: System Guid 
 A unique id for identifying the element info. See Also 
#### Reference
 ElementInfo Class ElementInfo Overload Ranorex.Core Namespace