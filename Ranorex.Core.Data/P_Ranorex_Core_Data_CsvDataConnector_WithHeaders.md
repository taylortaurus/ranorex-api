# CsvDataConnector.WithHeaders Property

> **Summary:** Gets or sets a value indicating whether the CSV file contains a header specifying column names.


| | CsvDataConnectorWithHeaders Property |
|---|---|

 
> **Summary:** Gets or sets a value indicating whether the CSV file contains a header specifying column names.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic bool WithHeaders { get; set; }Public Property WithHeaders As Boolean
	Get
	Set
```

 
#### Property Value
 Type: Boolean 
 true if the CSV file contains a header specifying column names; otherwise, false . Remarks This property influences the way data is parsed from and written to the CSV file. If setting this property to true , the first line in the file is regarded as the header containing the names of the data columns See Also 
#### Reference
 CsvDataConnector Class Ranorex.Core.Data Namespace