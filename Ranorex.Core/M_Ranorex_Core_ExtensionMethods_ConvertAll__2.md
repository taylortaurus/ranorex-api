# ExtensionMethods.ConvertAll(T, TOutput) Method

> **Summary:** Converts the items returned by enumerable to another type, and returns a list containing the converted elements.


| | ExtensionMethodsConvertAllT, TOutput Method |
|---|---|

 
> **Summary:** Converts the items returned by enumerable to another type, and returns a list containing the converted elements.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static List<TOutput> ConvertAll<T, TOutput>(
	IEnumerable<T> enumerable,
	Converter<T, TOutput> converter
)
Public Shared Function ConvertAll(Of T, TOutput) ( 
	enumerable As IEnumerable(Of T),
	converter As Converter(Of T, TOutput)
) As List(Of TOutput)
```

 
#### Parameters
 enumerable Type: System.Collections.Generic IEnumerable T 
 An IEnumerable T instance. converter Type: System Converter T , TOutput 
 A delegate that converts each element to another type. 
#### Type Parameters
 T The type of the items returned by enumerable . TOutput The type of the converted items in the returned list. 
#### Return Value
 Type: List TOutput 
 A list containing the converted items. See Also 
#### Reference
 ExtensionMethods Class Ranorex.Core Namespace