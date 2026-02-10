# Validate.Options Constructor (Boolean, ReportLevel, ReportLevel, Validate.ResultOption, Validate.ResultOption, Validate.ResultOption, Validate.ResultOption, Duration)

> **Summary:** Initializes a new instance of the ValidateOptions class.


| | ValidateOptions Constructor (Boolean, ReportLevel, ReportLevel, ValidateResultOption, ValidateResultOption, ValidateResultOption, ValidateResultOption, Duration) |
|---|---|

 
> **Summary:** Initializes a new instance of the [Validate Options](T_Ranorex_Validate_Options.md) class.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Options(
	bool exceptionOnFail,
	ReportLevel reportLevelOnFailure,
	ReportLevel reportLevelOnSuccess,
	ValidateResultOption reportScreenshot,
	ValidateResultOption reportSimilarity,
	ValidateResultOption reportDifferenceImages,
	ValidateResultOption reportExpectedAndActualImages,
	Duration gracePeriod
)Public Sub New ( 
	exceptionOnFail As Boolean,
	reportLevelOnFailure As ReportLevel,
	reportLevelOnSuccess As ReportLevel,
	reportScreenshot As ValidateResultOption,
	reportSimilarity As ValidateResultOption,
	reportDifferenceImages As ValidateResultOption,
	reportExpectedAndActualImages As ValidateResultOption,
	gracePeriod As Duration
)
```

 
#### Parameters
 exceptionOnFail Type: System Boolean 
 A value specifying if an exception should be thrown if the validation fails. reportLevelOnFailure Type: Ranorex ReportLevel 
 The report level used if the validation fails. reportLevelOnSuccess Type: Ranorex ReportLevel 
 The report level used if the validation succeeds. reportScreenshot Type: Ranorex Validate ResultOption 
 A value specifying whether to add a screenshot to the report. reportSimilarity Type: Ranorex Validate ResultOption 
 A value specifying whether to add similarity results to the report. reportDifferenceImages Type: Ranorex Validate ResultOption 
 A value specifying whether to add difference images to the report. reportExpectedAndActualImages Type: Ranorex Validate ResultOption 
 A value specifying whether to add the expected and actual images to the report. gracePeriod Type: Ranorex Duration 
 The grace period allowed for values to stabilize See Also 
#### Reference
 Validate Options Class Validate Options Overload Ranorex Namespace