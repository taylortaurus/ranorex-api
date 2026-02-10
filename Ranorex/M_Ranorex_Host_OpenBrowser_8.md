# Host.OpenBrowser Method (String, String, String, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean)

> **Summary:** Opens a web page in the specified browser.


| | HostOpenBrowser Method (String, String, String, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean) |
|---|---|

 
> **Summary:** Opens a web page in the specified browser.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic int OpenBrowser(
	string url,
	string browserName,
	string browserArgs,
	bool killExisting,
	bool maximized,
	bool clearCache,
	bool clearCodeCache,
	bool clearServiceWorker,
	bool incognitoMode,
	bool clearCookies,
	bool instrument
)Public Function OpenBrowser ( 
	url As String,
	browserName As String,
	browserArgs As String,
	killExisting As Boolean,
	maximized As Boolean,
	clearCache As Boolean,
	clearCodeCache As Boolean,
	clearServiceWorker As Boolean,
	incognitoMode As Boolean,
	clearCookies As Boolean,
	instrument As Boolean
) As Integer
```

 
#### Parameters
 url Type: System String 
 The URL of the web page to open. browserName Type: System String 
 The name of the browser to open. Can either be "firefox", "ie", "chrome", "chromium", "edge" or "edgechromium". browserArgs Type: System String 
 Additional command line arguments to pass to the browser. killExisting Type: System Boolean 
 Specifies whether any running browser instances should be closed first. maximized Type: System Boolean 
 Specifies whether the started browser instances should be started maximized. clearCache Type: System Boolean 
 Specifies whether cache should be cleared on browser start. clearCodeCache Type: System Boolean 
 Specifies whether code cache should be cleared on browser start. clearServiceWorker Type: System Boolean 
 Specifies whether Service Worker folder should be cleared on browser start. incognitoMode Type: System Boolean 
 Specifies whether the browser should start in incognito mode clearCookies Type: System Boolean 
 Specifies whether cookies should be deleted on browser start. instrument Type: System Boolean 
 Specifies whether the browser should be instrumented before browser start. 
#### Return Value
 Type: Int32 
 The process ID of the browser. 
#### Implements
 IHost OpenBrowser(String, String, String, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean) 
 See Also 
#### Reference
 Host Class OpenBrowser Overload Ranorex Namespace