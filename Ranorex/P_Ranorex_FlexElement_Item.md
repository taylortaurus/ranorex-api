# FlexElement.Item Property

> **Summary:** Gets the attribute with the specified name.


| | FlexElementItem Property |
|---|---|

 
> **Summary:** Gets the attribute with the specified name.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Flex (in Ranorex.Plugin.Flex.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic string this[
	string attributeName
] { get; set; }Public Default Property Item ( 
	attributeName As String
) As String
	Get
	Set
```

 
#### Parameters
 attributeName Type: System String 
 
#### Property Value
 Type: String 
 The attribute value or null if nothing was found for that name. Remarks When setting an attribute, an explicit type can be specified by enclosing the value in a <stringgt; or <numbergt; tag. For booleans use <truegt; or <falsegt; See Also 
#### Reference
 FlexElement Class Ranorex Namespace