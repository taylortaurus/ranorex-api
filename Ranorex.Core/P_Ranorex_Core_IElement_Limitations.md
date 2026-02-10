# IElement.Limitations Property

> **Summary:** Gets a list of technology specify limitations that are associated with this element.


| | IElementLimitations Property |
|---|---|

 
> **Summary:** Gets a list of technology specify limitations that are associated with this element.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyIList<TechnologyLimitation> Limitations { get; }ReadOnly Property Limitations As IList(Of TechnologyLimitation)
	Get
```

 
#### Property Value
 Type: IList TechnologyLimitation Remarks The list implementation checks for duplicates and null entries and does not add/insert such entries. See Also 
#### Reference
 IElement Interface Ranorex.Core Namespace