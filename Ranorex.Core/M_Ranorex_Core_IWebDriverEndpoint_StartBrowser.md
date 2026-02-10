# IWebDriverEndpoint.StartBrowser Method

> **Summary:** Opens a new browser and returns the web driver endpoint that can be used to automate that browser instance.


| | IWebDriverEndpointStartBrowser Method |
|---|---|

 
> **Summary:** Opens a new browser and returns the web driver endpoint that can be used to automate that browser instance.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Plugin.WebDriver (in Ranorex.Plugin.WebDriver.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyIWebDriver StartBrowser(
	string browser,
	string url
)Function StartBrowser ( 
	browser As String,
	url As String
) As IWebDriver
```

 
#### Parameters
 browser Type: System String 
 The name of the browser to open. Possible values are all WebDriver desired capability default names: 'firefox', 'phantomjs', 'internetexplorer, 'Edge', 'HtmlUnit', 'htmlunitwithjavascript, 'iphone', 'ipad, 'chrome', 'android', 'opera' & 'safari'. url Type: System String 
 The site to open initially in the newly opened browser. 
#### Return Value
 Type: IWebDriver 
 A webdriver instance that can be used to automate this browser instance. Remarks This call will only work if the driver required by the given capabilities is available at the selenium server instance this endpoint is communicating with. See Also 
#### Reference
 IWebDriverEndpoint Interface Ranorex.Core Namespace