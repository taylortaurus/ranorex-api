# Element.Limitations Property

> **Summary:** Gets a list of technology specify limitations that are associated with this element.


| | ElementLimitations Property |
|---|---|

 
> **Summary:** Gets a list of technology specify limitations that are associated with this element.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[TypeConverterAttribute(typeof(CollectionConverter))]
public IList<TechnologyLimitation> Limitations { get; }<TypeConverterAttribute(GetType(CollectionConverter))>
Public ReadOnly Property Limitations As IList(Of TechnologyLimitation)
	Get
```

 
#### Property Value
 Type: IList TechnologyLimitation 
#### Implements
 IElement Limitations 
 Remarks The list implementation checks for duplicates and null entries and does not add/insert such entries. See Also 
#### Reference
 Element Class Ranorex.Core Namespace