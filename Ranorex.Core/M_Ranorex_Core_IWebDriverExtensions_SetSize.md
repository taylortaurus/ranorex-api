# IWebDriverExtensions.SetSize Method

> **Summary:** Sets the size for the browser window associated with this driver instance.


| | IWebDriverExtensionsSetSize Method |
|---|---|

 
> **Summary:** Sets the size for the browser window associated with this driver instance.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Plugin.WebDriver (in Ranorex.Plugin.WebDriver.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void SetSize(
	this IWebDriver driver,
	Size size
)<ExtensionAttribute>
Public Shared Sub SetSize ( 
	driver As IWebDriver,
	size As Size
)
```

 
#### Parameters
 driver Type: IWebDriver 
 The driver instance size Type: System.Drawing Size 
 The desired size of the browser window in pixel. 
#### Usage Note
 In Visual Basic and C#, you can call this method as an instance method on any object of type IWebDriver . When you use instance method syntax to call this method, omit the first parameter. For more information, see Extension Methods (Visual Basic) or Extension Methods (C# Programming Guide) . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | if driver is **null** |

 Remarks This method is not supported by all browsers and/or selenium vendors/versions. See Also 
#### Reference
 IWebDriverExtensions Class Ranorex.Core Namespace