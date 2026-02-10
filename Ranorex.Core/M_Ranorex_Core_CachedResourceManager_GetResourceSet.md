# CachedResourceManager.GetResourceSet Method

> **Summary:** Gets the ResourceSet for a particular culture.


| | CachedResourceManagerGetResourceSet Method |
|---|---|

 
> **Summary:** Gets the [ResourceSet](https://docs.microsoft.com/dotnet/api/system.resources.resourceset) for a particular culture.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic override ResourceSet GetResourceSet(
	CultureInfo culture,
	bool createIfNotExists,
	bool tryParents
)Public Overrides Function GetResourceSet ( 
	culture As CultureInfo,
	createIfNotExists As Boolean,
	tryParents As Boolean
) As ResourceSet
```

 
#### Parameters
 culture Type: System.Globalization CultureInfo 
 The CultureInfo to look for. createIfNotExists Type: System Boolean 
 If true and if the ResourceSet has not been loaded yet, load it. tryParents Type: System Boolean 
 If the ResourceSet cannot be loaded, try parent CultureInfo objects to see if they exist. 
#### Return Value
 Type: ResourceSet 
 The specified ResourceSet . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | The culture parameter is null . |

 See Also 
#### Reference
 CachedResourceManager Class Ranorex.Core Namespace