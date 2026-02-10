# CachedResourceManager.GetString Method (String, CultureInfo)

> **Summary:** Gets the value of the String resource localized for the specified culture.


| | CachedResourceManagerGetString Method (String, CultureInfo) |
|---|---|

 
> **Summary:** Gets the value of the [String](https://docs.microsoft.com/dotnet/api/system.string) resource localized for the specified culture.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic override string GetString(
	string name,
	CultureInfo culture
)Public Overrides Function GetString ( 
	name As String,
	culture As CultureInfo
) As String
```

 
#### Parameters
 name Type: System String 
 The name of the resource to get. culture Type: System.Globalization CultureInfo 
 The CultureInfo object that represents the culture for which the resource is localized. Note that if the resource is not localized for this culture, the lookup will fall back using the culture's Parent property, stopping after looking in the neutral culture. If this value is null , the CultureInfo is obtained using the culture's CurrentUICulture property. 
#### Return Value
 Type: String 
 The value of the resource localized for the specified culture. If a best match is not possible, null is returned. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | The name parameter is null . |
| [InvalidOperationException](https://docs.microsoft.com/dotnet/api/system.invalidoperationexception) | The value of the specified resource is not a [String](https://docs.microsoft.com/dotnet/api/system.string). |
| [MissingManifestResourceException](https://docs.microsoft.com/dotnet/api/system.resources.missingmanifestresourceexception) | No usable set of resources has been found, and there are no neutral culture resources. |

 See Also 
#### Reference
 CachedResourceManager Class GetString Overload Ranorex.Core Namespace