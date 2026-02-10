# TechnologyLimitation.Builder.WizardInfo Method

> **Summary:** Attach information for use by the instrumentation wizard.


| | TechnologyLimitationBuilderWizardInfo Method |
|---|---|

 
> **Summary:** Attach information for use by the instrumentation wizard.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic TechnologyLimitationBuilder WizardInfo(
	string pageName,
	IDictionary<string, string> properties
)Public Function WizardInfo ( 
	pageName As String,
	properties As IDictionary(Of String, String)
) As TechnologyLimitationBuilder
```

 
#### Parameters
 pageName Type: System String 
 The name of the wizard page to use. Set to null if no wizard page is available. properties Type: System.Collections.Generic IDictionary String , String 
 Properties to pass to the wizard page. 
#### Return Value
 Type: TechnologyLimitation Builder 
 A new Builder instance using the new setting. See Also 
#### Reference
 TechnologyLimitation Builder Class Ranorex.Core Namespace