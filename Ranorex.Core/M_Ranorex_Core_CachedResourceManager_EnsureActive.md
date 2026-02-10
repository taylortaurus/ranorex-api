# CachedResourceManager.EnsureActive Method

> **Summary:** Ensures that the specified original resource manager used by targetType is replaced by a CachedResourceManager instance wrapping the original instance.


| | CachedResourceManagerEnsureActive Method |
|---|---|

 
> **Summary:** Ensures that the specified original resource manager used by targetType is replaced by a [CachedResourceManager](T_Ranorex_Core_CachedResourceManager.md) instance wrapping the original instance.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void EnsureActive(
	Type targetType
)Public Shared Sub EnsureActive ( 
	targetType As Type
)
```

 
#### Parameters
 targetType Type: System Type 
 A auto-generated resource type that should use a CachedResourceManager instance wrapping the original resource manager. See Also 
#### Reference
 CachedResourceManager Class Ranorex.Core Namespace