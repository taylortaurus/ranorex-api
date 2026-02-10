# Keyboard.CharacterMappingEnabled Property

> **Summary:** Gets or sets a value whether Unicode characters are tried to be mapped to virtual keyboard inputs.


| | KeyboardCharacterMappingEnabled Property |
|---|---|

 
> **Summary:** Gets or sets a value whether Unicode characters are tried to be mapped to virtual keyboard inputs.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool CharacterMappingEnabled { get; set; }Public Shared Property CharacterMappingEnabled As Boolean
	Get
	Set
```

 
#### Property Value
 Type: Boolean 
 True to enable Unicode character mapping, false to disable. Default is true . Remarks If this property is true , in the keyboard methods that take Unicode characters as input the Unicode characters are tried to be mapped to virtual keyboard inputs instead of being directly send to the system as Unicode character input. 
If you are working with multiple input locales at the same time, it is usually better to turn character mapping off, i.e. to set this property to false .
 See Also 
#### Reference
 Keyboard Class Ranorex Namespace