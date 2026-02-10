# IHost.OpenBrowser Method (String, String, String, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean)

> **Summary:** Opens a web page in the specified browser.


| | IHostOpenBrowser Method (String, String, String, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean) |
|---|---|

 
**Note: This API is now obsolete.**
 
> **Summary:** Opens a web page in the specified browser.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[ObsoleteAttribute("This method is obsolete, use int OpenBrowser(string url, string browserName, string browserArgs, bool killExisting, bool maximized, bool clearCache, bool incognitoMode, bool clearCookies, bool instrument) instead")]
int OpenBrowser(
	string url,
	string browserName,
	string browserArgs,
	bool killExisting,
	bool maximized,
	bool clearCache,
	bool clearCodeCache,
	bool clearServiceWorker,
	bool incognitoMode,
	bool clearCookies
)<ObsoleteAttribute("This method is obsolete, use int OpenBrowser(string url, string browserName, string browserArgs, bool killExisting, bool maximized, bool clearCache, bool incognitoMode, bool clearCookies, bool instrument) instead")>
Function OpenBrowser ( 
	url As String,
	browserName As String,
	browserArgs As String,
	killExisting As Boolean,
	maximized As Boolean,
	clearCache As Boolean,
	clearCodeCache As Boolean,
	clearServiceWorker As Boolean,
	incognitoMode As Boolean,
	clearCookies As Boolean
) As Integer
```

 
#### Parameters
 url Type: System String 
 The URL of the web page to open. browserName Type: System String 
 The name of the browser to open. Can either be "firefox", "ie", "chrome", "chromium" or "edge". browserArgs Type: System String 
 Additional command line arguments to pass to the browser. killExisting Type: System Boolean 
 Specifies whether any running browser instances should be closed first. maximized Type: System Boolean 
 Specifies whether the started browser instances should be started maximized. clearCache Type: System Boolean 
 Specifies whether cache should be cleared on browser start. clearCodeCache Type: System Boolean 
 Specifies whether code cache should be cleared on browser start. clearServiceWorker Type: System Boolean 
 Specifies whether Service Worker folder should be cleared on browser start. incognitoMode Type: System Boolean 
 Specifies whether the browser should start in incognito mode clearCookies Type: System Boolean 
 Specifies whether cookies should be deleted on browser start. 
#### Return Value
 Type: Int32 
 The process ID of the browser. See Also 
#### Reference
 IHost Interface OpenBrowser Overload Ranorex.Core Namespace