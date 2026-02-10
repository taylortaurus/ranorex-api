# Imaging.FindOptions.GetHashCode Method

> **Summary:** Returns a static, very poor performing hash code!


| | ImagingFindOptionsGetHashCode Method |
|---|---|

 
> **Summary:** Returns a static, very poor performing hash code!
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic override int GetHashCode()Public Overrides Function GetHashCode As Integer
```

 
#### Return Value
 Type: Int32 
 A hash code for this instance. Remarks Since Imaging FindOptions instances are not immutable, the only way to satisfy all Equals(Object) and GetHashCode requirements is to return a static number for all Imaging FindOptions instances. Consequently, the performance of a hash table storing Imaging FindOptions instances will be very poor (hash table degenerates to list)! See Also 
#### Reference
 Imaging FindOptions Class Ranorex Namespace