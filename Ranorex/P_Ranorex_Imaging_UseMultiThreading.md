# Imaging.UseMultiThreading Property

> **Summary:** Gets a sets a value disabling or enabling multi-threading for Contains(Element, Bitmap) or Find(Element, Bitmap) operations. True by default.


| | ImagingUseMultiThreading Property |
|---|---|

 
> **Summary:** Gets a sets a value disabling or enabling multi-threading for [Contains(Element, Bitmap)](M_Ranorex_Imaging_Contains.md) or [Find(Element, Bitmap)](M_Ranorex_Imaging_Find.md) operations. True by default.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool UseMultiThreading { get; set; }Public Shared Property UseMultiThreading As Boolean
	Get
	Set
```

 
#### Property Value
 Type: Boolean Remarks If this is set to false operations related to Contains(Element, Bitmap) or Find(Element, Bitmap) will take longer, if this is set to true the processor may be fully utilized until the operation finishes and other tasks may take longer. See Also 
#### Reference
 Imaging Class Ranorex Namespace