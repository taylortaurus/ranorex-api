# ExtensionMethods.ForEach(T) Method

> **Summary:** Performs the specified action on each item returned by enumerable.


| | ExtensionMethodsForEachT Method |
|---|---|

 
> **Summary:** Performs the specified action on each item returned by enumerable .
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void ForEach<T>(
	IEnumerable<T> enumerable,
	Action<T> action
)
Public Shared Sub ForEach(Of T) ( 
	enumerable As IEnumerable(Of T),
	action As Action(Of T)
)
```

 
#### Parameters
 enumerable Type: System.Collections.Generic IEnumerable T 
 An IEnumerable T instance. action Type: System Action T 
 The Action T delegate to perform on each item returned by enumerable . 
#### Type Parameters
 T The type of the items returned by enumerable . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | enumerable or action is a null reference. |

 See Also 
#### Reference
 ExtensionMethods Class Ranorex.Core Namespace