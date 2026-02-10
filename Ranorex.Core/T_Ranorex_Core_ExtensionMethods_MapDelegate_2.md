# ExtensionMethods.MapDelegate(T, S) Delegate

> **Summary:** A delegate representing a function which maps objects of type T to type S.


| | ExtensionMethodsMapDelegateT, S Delegate |
|---|---|

 
> **Summary:** A delegate representing a function which maps objects of type T to type S.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic delegate S MapDelegate<T, S>(
	T src
)
Public Delegate Function MapDelegate(Of T, S) ( 
	src As T
) As S
```

 
#### Parameters
 src Type: T 
 Input object. 
#### Type Parameters
 T Input type. S Output type. 
#### Return Value
 Type: S 
 Mapped output object. See Also 
#### Reference
 Ranorex.Core Namespace