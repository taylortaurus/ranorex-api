# RxAggregateException.Flatten Method

> **Summary:** Flattens an RxAggregateException instances into a single, new instance.


| | RxAggregateExceptionFlatten Method |
|---|---|

 
> **Summary:** Flattens an [RxAggregateException](T_Ranorex_RxAggregateException.md) instances into a single, new instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic RxAggregateException Flatten()Public Function Flatten As RxAggregateException
```

 
#### Return Value
 Type: RxAggregateException 
 A new, flattened RxAggregateException . Remarks If any inner exceptions are themselves instances of RxAggregateException , this method will recursively flatten all of them. The inner exceptions returned in the new RxAggregateException will be the union of all of the inner exceptions from exception tree rooted at the provided RxAggregateException instance. See Also 
#### Reference
 RxAggregateException Class Ranorex Namespace