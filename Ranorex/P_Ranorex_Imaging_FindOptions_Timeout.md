# Imaging.FindOptions.Timeout Property

> **Summary:** Gets or sets the timeout used to search for the specified feature.


| | ImagingFindOptionsTimeout Property |
|---|---|

 
> **Summary:** Gets or sets the timeout used to search for the specified feature.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Duration Timeout { get; set; }Public Property Timeout As Duration
	Get
	Set
```

 
#### Property Value
 Type: Duration Remarks The timeout specifies the time to iteratively search for the specified feature, i.e. when to stop searching anew. The timeout will not abort a search iteration, i.e. if a single search iteration takes 5 seconds and the timeout is set to 8 seconds, the search will return after 10 seconds (after performing two search iterations). 
Additionally, the timeout only applies to searches done on elements, not on bitmaps directly, because only then the searched image can be updated.
 See Also 
#### Reference
 Imaging FindOptions Class Ranorex Namespace