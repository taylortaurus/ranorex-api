# Keyboard.AbortKey Property

> **Summary:** Gets or sets a key-modifier combination that aborts the current thread if pressed.


| | KeyboardAbortKey Property |
|---|---|

 
> **Summary:** Gets or sets a key-modifier combination that aborts the current thread if pressed.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Keys AbortKey { get; set; }Public Shared Property AbortKey As Keys
	Get
	Set
```

 
#### Property Value
 Type: Keys Remarks If the abort key is pressed, the thread that set the AbortKey is aborted; i.e. a ThreadAbortException is raised in the thread that set the AbortKey . See Also 
#### Reference
 Keyboard Class Ranorex Namespace