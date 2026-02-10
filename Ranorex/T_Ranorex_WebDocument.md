# WebDocument Class

> **Summary:** The element represents a web document opened as a browser tab or embedded in another application.


| | WebDocument Class |
|---|---|

 
> **Summary:** The element represents a web document opened as a browser tab or embedded in another application.
 Inheritance Hierarchy System Object 
 Ranorex Adapter 
 Ranorex WebDocument 
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Web (in Ranorex.Plugin.Web.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class WebDocument : AdapterPublic Class WebDocument
	Inherits Adapter
```

 
The WebDocument type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [WebDocument ](M_Ranorex_WebDocument__ctor.md) | Creates a new WebDocument adapter instance. This constructor is used internally by the Ranorex Core Framework for performance issues! |
| | [WebDocument(Element)](M_Ranorex_WebDocument__ctor_1.md) | Creates a new WebDocument adapter instance. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Browser](P_Ranorex_WebDocument_Browser.md) | The browser form that this document is shown in. |
| | [BrowserName](P_Ranorex_WebDocument_BrowserName.md) | The name of the browser that this document is shown in. |
| | [BrowserVersion](P_Ranorex_WebDocument_BrowserVersion.md) | The version of the browser that this document is shown in. |
| | [Children](P_Ranorex_Adapter_Children.md) | Gets the immediate children of this adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Domain](P_Ranorex_WebDocument_Domain.md) | The domain name part of the PageUrl. |
| | [Element](P_Ranorex_Adapter_Element.md) | The element associated with this adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Enabled](P_Ranorex_Adapter_Enabled.md) | True if the element is enabled. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [FlavorName](P_Ranorex_Adapter_FlavorName.md) | The name of the flavor this element belongs to. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [FullScreen](P_Ranorex_WebDocument_FullScreen.md) | True if the browser is in full screen mode. |
| | [HasFocus](P_Ranorex_Adapter_HasFocus.md) | True if the element has the focus. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [IsSnapshot](P_Ranorex_Adapter_IsSnapshot.md) | Gets a value indicating whether this instance is a snapshot. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [MaxScreenshotHeight](P_Ranorex_WebDocument_MaxScreenshotHeight.md) | Maximum height of screen-shot captured. Default is 32768. Property is used in [CaptureFullPageScreenshot(WebDocument CapturePageFlags)](M_Ranorex_WebDocument_CaptureFullPageScreenshot.md) method. |
| | [MaxScreenshotWidth](P_Ranorex_WebDocument_MaxScreenshotWidth.md) | Maximum width of screen-shot captured. Default is 8192. Property is used in [CaptureFullPageScreenshot(WebDocument CapturePageFlags)](M_Ranorex_WebDocument_CaptureFullPageScreenshot.md) method. |
| | [Page](P_Ranorex_WebDocument_Page.md) | The page part of the PageUrl. |
| | [PageUrl](P_Ranorex_WebDocument_PageUrl.md) | The url of the web document. |
| | [Parent](P_Ranorex_Adapter_Parent.md) | Gets the parent of this adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Path](P_Ranorex_WebDocument_Path.md) | The path part of the PageUrl. |
| | [RequiredCapabilities](P_Ranorex_WebDocument_RequiredCapabilities.md) | Capabilities required by the adapter implementation. (Overrides [Adapter RequiredCapabilities](P_Ranorex_Adapter_RequiredCapabilities.md).) |
| | [ScreenRectangle](P_Ranorex_Adapter_ScreenRectangle.md) | The bounding rectangle of the element in screen coordinates. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [State](P_Ranorex_WebDocument_State.md) | The current load state of the web document (invalid, loading, loaded, interactive, complete). |
| | [UseEnsureVisible](P_Ranorex_Adapter_UseEnsureVisible.md) | Gets or sets a value indicating whether [EnsureVisible ](M_Ranorex_Adapter_EnsureVisible.md) should be called before [Click ](M_Ranorex_Adapter_Click.md), [DoubleClick ](M_Ranorex_Adapter_DoubleClick.md), or [MoveTo ](M_Ranorex_Adapter_MoveTo.md) actions on this adapter instance. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Valid](P_Ranorex_Adapter_Valid.md) | Returns true if the element is believed to be valid. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Visible](P_Ranorex_Adapter_Visible.md) | True if the element is visible. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [As T ](M_Ranorex_Adapter_As__1.md) | Returns an adapter of the specified type for the underlying element of the current adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [CaptureCompressedImage](M_Ranorex_Adapter_CaptureCompressedImage.md) | Captures a PNG image of the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [CaptureFullPageScreenshot(WebDocument CapturePageFlags)](M_Ranorex_WebDocument_CaptureFullPageScreenshot.md) | Captures a full page screen shot of the WebDocument. |
| | [CaptureFullPageScreenshot(Int32, Double, Int32, WebDocument CapturePageFlags, Action WebDocument, Int32, Int32 )](M_Ranorex_WebDocument_CaptureFullPageScreenshot_1.md) | Captures a full page screen-shot of the WebDocument. |
| | [CheckDuplicateElementIds](M_Ranorex_WebDocument_CheckDuplicateElementIds.md) | Checks the WebDocument (not including child frames) for duplicate element 'id' attributes. |
| | [Click ](M_Ranorex_Adapter_Click.md) | Clicks on the adapter with the left mouse button. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Click(MouseButtons)](M_Ranorex_Adapter_Click_6.md) | Clicks on the adapter with the specified mouse buttons. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Click(Duration)](M_Ranorex_Adapter_Click_1.md) | Clicks on the adapter with the left mouse button. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Click(Location)](M_Ranorex_Adapter_Click_2.md) | Clicks on the adapter at the specified location. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Click(Int32, Duration)](M_Ranorex_Adapter_Click_5.md) | Clicks on the adapter with the left mouse button the specified number of times . (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Click(MouseButtons, Duration)](M_Ranorex_Adapter_Click_7.md) | Clicks on the adapter with the specified mouse buttons. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Click(MouseButtons, Location)](M_Ranorex_Adapter_Click_8.md) | Clicks on the adapter with the specified mouse buttons at a specific location location . (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Click(Location, Duration)](M_Ranorex_Adapter_Click_3.md) | Clicks on the adapter at a specific location. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Click(MouseButtons, Location, Duration)](M_Ranorex_Adapter_Click_9.md) | Clicks on the adapter with the specified mouse buttons at a given location. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Click(MouseButtons, Int32, Duration)](M_Ranorex_Adapter_Click_11.md) | Clicks on the adapter with the specified mouse buttons the specified number of times . (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Click(Location, Int32, Duration)](M_Ranorex_Adapter_Click_4.md) | Clicks on the adapter at a specific location, with the left mouse button, the specified number of times . (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Click(MouseButtons, Location, Int32, Duration)](M_Ranorex_Adapter_Click_10.md) | Clicks at the specified location relative to the adapter with the specified mouse buttons the specified number of times . (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [ClickWithoutBoundsCheck(Location)](M_Ranorex_Adapter_ClickWithoutBoundsCheck.md) | Clicks on the adapter at the specified location, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [ClickWithoutBoundsCheck(MouseButtons, Location)](M_Ranorex_Adapter_ClickWithoutBoundsCheck_3.md) | Clicks on the adapter with the specified mouse buttons at a specific location location , without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [ClickWithoutBoundsCheck(Location, Duration)](M_Ranorex_Adapter_ClickWithoutBoundsCheck_1.md) | Clicks on the adapter at a specific location, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [ClickWithoutBoundsCheck(MouseButtons, Location, Duration)](M_Ranorex_Adapter_ClickWithoutBoundsCheck_4.md) | Clicks on the adapter with the specified mouse buttons at a given location, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [ClickWithoutBoundsCheck(Location, Int32, Duration)](M_Ranorex_Adapter_ClickWithoutBoundsCheck_2.md) | Clicks on the adapter at a specific location, with the left mouse button, the specified number of times , without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [ClickWithoutBoundsCheck(MouseButtons, Location, Int32, Duration)](M_Ranorex_Adapter_ClickWithoutBoundsCheck_5.md) | Clicks at the specified location relative to the adapter with the specified mouse buttons the specified number of times , without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Close](M_Ranorex_WebDocument_Close.md) | Closes the browser window or tab. |
| | [DoubleClick ](M_Ranorex_Adapter_DoubleClick.md) | DoubleClicks on the adapter with the left mouse button. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [DoubleClick(MouseButtons)](M_Ranorex_Adapter_DoubleClick_4.md) | DoubleClicks on the adapter with the specified mouse buttons. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [DoubleClick(Duration)](M_Ranorex_Adapter_DoubleClick_1.md) | DoubleClicks on the adapter with the left mouse button. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [DoubleClick(Location)](M_Ranorex_Adapter_DoubleClick_2.md) | DoubleClicks on the adapter with the left mouse button at a specific location location . (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [DoubleClick(MouseButtons, Duration)](M_Ranorex_Adapter_DoubleClick_5.md) | DoubleClicks on the adapter with the specified mouse buttons. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [DoubleClick(MouseButtons, Location)](M_Ranorex_Adapter_DoubleClick_6.md) | DoubleClicks on the adapter with the specified mouse buttons at a specific location location . (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [DoubleClick(Location, Duration)](M_Ranorex_Adapter_DoubleClick_3.md) | DoubleClicks on the adapter at a specific location. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [DoubleClick(MouseButtons, Location, Duration)](M_Ranorex_Adapter_DoubleClick_7.md) | DoubleClicks on the adapter with the specified mouse buttons at a given location. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [DoubleClickWithoutBoundsCheck(Location)](M_Ranorex_Adapter_DoubleClickWithoutBoundsCheck.md) | DoubleClicks on the adapter with the left mouse button at a specific location location , without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [DoubleClickWithoutBoundsCheck(MouseButtons, Location)](M_Ranorex_Adapter_DoubleClickWithoutBoundsCheck_2.md) | DoubleClicks on the adapter with the specified mouse buttons at a specific location location , without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [DoubleClickWithoutBoundsCheck(Location, Duration)](M_Ranorex_Adapter_DoubleClickWithoutBoundsCheck_1.md) | DoubleClicks on the adapter at a specific location, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [DoubleClickWithoutBoundsCheck(MouseButtons, Location, Duration)](M_Ranorex_Adapter_DoubleClickWithoutBoundsCheck_3.md) | DoubleClicks on the adapter with the specified mouse buttons at a given location, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [DoubleTap ](M_Ranorex_Adapter_DoubleTap.md) | Performs a double tap action on the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [DoubleTap(Location)](M_Ranorex_Adapter_DoubleTap_1.md) | Performs a double tap action on the adapter with the specified location. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [DoubleTap(Double, Double)](M_Ranorex_Adapter_DoubleTap_2.md) | Performs a double tap action on the adapter with the specified location. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [DoubleTap(Int32, Int32)](M_Ranorex_Adapter_DoubleTap_3.md) | Performs a double tap action on the adapter with the specified location. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [DoubleTapWithoutBoundsCheck(Location)](M_Ranorex_Adapter_DoubleTapWithoutBoundsCheck.md) | Performs a double tap action on the adapter with the specified location, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [DoubleTapWithoutBoundsCheck(Double, Double)](M_Ranorex_Adapter_DoubleTapWithoutBoundsCheck_1.md) | Performs a double tap action on the adapter with the specified location, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [DoubleTapWithoutBoundsCheck(Int32, Int32)](M_Ranorex_Adapter_DoubleTapWithoutBoundsCheck_2.md) | Performs a double tap action on the adapter with the specified location, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [EnsureVisible](M_Ranorex_Adapter_EnsureVisible.md) | Ensures that the element is visible to the user. This is usually accomplished by bringing the element or one of its ancestors to foreground. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ExecuteScript](M_Ranorex_WebDocument_ExecuteScript.md) | Executes javascript code inside the web document. |
| | [Filter T ](M_Ranorex_Adapter_Filter__1.md) | Filters the given element list by the specified adapter type. The returned adapter list correspond to the elements that could be converted to the specified adapter type. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Find T (RxPath)](M_Ranorex_Adapter_Find__1.md) | Applies a Ranorex Path to the adapter, returning instances of a specific adapter type (e.g. Role or Capability). (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Find T (RxPath, Duration)](M_Ranorex_Adapter_Find__1_1.md) | Applies a Ranorex Path to the adapter, returning instances of a specific adapter type (e.g. Role or Capability). (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [FindChild T ](M_Ranorex_Adapter_FindChild__1.md) | Finds an immediate child element of the given capability adapter type. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [FindChild T (String)](M_Ranorex_Adapter_FindChild__1_1.md) | **Obsolete. ** Finds an immediate child element of the given capability adapter type with a specific label. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [FindChildren T ](M_Ranorex_Adapter_FindChildren__1.md) | Finds immediate child elements of the given capability adapter type. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [FindChildren T (String)](M_Ranorex_Adapter_FindChildren__1_1.md) | **Obsolete. ** Finds immediate child elements of the given capability adapter type with a specific label. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [FindDescendant T ](M_Ranorex_Adapter_FindDescendant__1.md) | Finds a descendant of the given capability adapter type. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [FindDescendant T (String)](M_Ranorex_Adapter_FindDescendant__1_1.md) | **Obsolete. ** Finds a descendant of the given capability adapter type with a specific label. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [FindDescendants T ](M_Ranorex_Adapter_FindDescendants__1.md) | Finds all descendants of the given capability adapter type. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [FindDescendants T (String)](M_Ranorex_Adapter_FindDescendants__1_1.md) | **Obsolete. ** Finds all descendants of the given capability adapter type with a specific label. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [FindSingle(RxPath)](M_Ranorex_Adapter_FindSingle.md) | Applies a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Adapter_Element.md). (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [FindSingle(RxPath, Duration)](M_Ranorex_Adapter_FindSingle_1.md) | Applies a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Adapter_Element.md). (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Focus](M_Ranorex_Adapter_Focus.md) | Tries to set the focus on the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [FromElement](M_Ranorex_WebDocument_FromElement.md) | Converts an [Element](../Ranorex.Core/T_Ranorex_Core_Element.md) to an instance of this class. |
| | [FromPath](M_Ranorex_WebDocument_FromPath.md) | Converts a string to an instance of this class by searching the root. |
| | [GetAttributeValue T ](M_Ranorex_Adapter_GetAttributeValue__1.md) | Gets an attribute value using a generic return type. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHtml](M_Ranorex_WebDocument_GetHtml.md) | Retrieves the HTML source text of the web document. |
| | [GetPath ](M_Ranorex_Adapter_GetPath.md) | Builds an absolute RxPath to the element, using the 'Default' path-build mode. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [GetPath(PathBuildMode)](M_Ranorex_Adapter_GetPath_1.md) | Builds an absolute RxPath to the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [LongTouch ](M_Ranorex_Adapter_LongTouch.md) | Performs a long touch action on the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [LongTouch(Duration)](M_Ranorex_Adapter_LongTouch_1.md) | Performs a long touch action on the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [LongTouch(Location)](M_Ranorex_Adapter_LongTouch_2.md) | Performs a long touch action on the adapter with the specified location. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [LongTouch(Double, Double)](M_Ranorex_Adapter_LongTouch_4.md) | Performs a long touch action on the adapter with the specified location. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [LongTouch(Int32, Int32)](M_Ranorex_Adapter_LongTouch_6.md) | Performs a long touch action on the adapter with the specified location. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [LongTouch(Location, Duration)](M_Ranorex_Adapter_LongTouch_3.md) | Performs a long touch action on the adapter with the specified location. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [LongTouch(Double, Double, Duration)](M_Ranorex_Adapter_LongTouch_5.md) | Performs a long touch action on the adapter with the specified location. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [LongTouch(Int32, Int32, Duration)](M_Ranorex_Adapter_LongTouch_7.md) | Performs a long touch action on the adapter with the specified location. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [LongTouchWithoutBoundsCheck(Location)](M_Ranorex_Adapter_LongTouchWithoutBoundsCheck.md) | Performs a long touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [LongTouchWithoutBoundsCheck(Double, Double)](M_Ranorex_Adapter_LongTouchWithoutBoundsCheck_2.md) | Performs a long touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [LongTouchWithoutBoundsCheck(Int32, Int32)](M_Ranorex_Adapter_LongTouchWithoutBoundsCheck_4.md) | Performs a long touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [LongTouchWithoutBoundsCheck(Location, Duration)](M_Ranorex_Adapter_LongTouchWithoutBoundsCheck_1.md) | Performs a long touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [LongTouchWithoutBoundsCheck(Double, Double, Duration)](M_Ranorex_Adapter_LongTouchWithoutBoundsCheck_3.md) | Performs a long touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [LongTouchWithoutBoundsCheck(Int32, Int32, Duration)](M_Ranorex_Adapter_LongTouchWithoutBoundsCheck_5.md) | Performs a long touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MoveTo ](M_Ranorex_Adapter_MoveTo.md) | Moves the mouse to the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [MoveTo(Duration)](M_Ranorex_Adapter_MoveTo_1.md) | Moves the mouse to the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [MoveTo(Location)](M_Ranorex_Adapter_MoveTo_2.md) | Moves the mouse to the specified location in the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [MoveTo(Location, Duration)](M_Ranorex_Adapter_MoveTo_3.md) | Moves the mouse to the specified location in the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [MoveToWithoutBoundsCheck(Location)](M_Ranorex_Adapter_MoveToWithoutBoundsCheck.md) | Moves the mouse to the specified location in the adapter, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [MoveToWithoutBoundsCheck(Location, Duration)](M_Ranorex_Adapter_MoveToWithoutBoundsCheck_1.md) | Moves the mouse to the specified location in the adapter, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Navigate(String)](M_Ranorex_WebDocument_Navigate.md) | Instructs the web browser associated with this web document to navigate to the specified url . |
| | [Navigate(String, Boolean)](M_Ranorex_WebDocument_Navigate_1.md) | Instructs the web browser associated with this web document to navigate to the specified url . |
| | [Navigate(String, Boolean, Duration)](M_Ranorex_WebDocument_Navigate_2.md) | Instructs the web browser associated with this web document to navigate to the specified url . |
| | [PressKeys(String)](M_Ranorex_Adapter_PressKeys.md) | Tries to set focus to the adapter and then presses the keys specified by sequence . (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [PressKeys(String, Duration)](M_Ranorex_Adapter_PressKeys_1.md) | Tries to set focus to the adapter and then presses the keys specified by sequence . (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Swipe(GestureDirection, Distance)](M_Ranorex_Adapter_Swipe.md) | Performs a 'Swipe' operation that starts on the center point of the element with a specific direction. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Swipe(Location, GestureDirection, Distance, Duration, Int32)](M_Ranorex_Adapter_Swipe_1.md) | Performs a 'Swipe' operations that starts at the point of the element specified by location. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [SwipeWithoutBoundsCheck](M_Ranorex_Adapter_SwipeWithoutBoundsCheck.md) | Performs a 'Swipe' operations that starts at the point of the element specified by location, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [ToString](M_Ranorex_Adapter_ToString.md) | Returns a [String](https://docs.microsoft.com/dotnet/api/system.string) that represents the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Touch ](M_Ranorex_Adapter_Touch.md) | Performs a touch action on the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Touch(Duration)](M_Ranorex_Adapter_Touch_1.md) | Performs a touch action on the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Touch(Location)](M_Ranorex_Adapter_Touch_2.md) | Performs a touch action on the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Touch(Double, Double)](M_Ranorex_Adapter_Touch_4.md) | Performs a touch action on the adapter with the specified location. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Touch(Int32, Int32)](M_Ranorex_Adapter_Touch_7.md) | Performs a touch action on the adapter with the specified location. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Touch(Location, Duration)](M_Ranorex_Adapter_Touch_3.md) | Performs a touch action on the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Touch(Double, Double, Duration)](M_Ranorex_Adapter_Touch_5.md) | Performs a touch action on the adapter with the specified location. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Touch(Int32, Location, Duration)](M_Ranorex_Adapter_Touch_6.md) | Performs a touch action on the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [Touch(Int32, Int32, Duration)](M_Ranorex_Adapter_Touch_8.md) | Performs a touch action on the adapter with the specified location. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchEnd(Location)](M_Ranorex_Adapter_TouchEnd.md) | Finishes a multi touch operation on the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchEnd(Double, Double)](M_Ranorex_Adapter_TouchEnd_2.md) | Finishes a multi touch operation on the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchEnd(Int32, Location)](M_Ranorex_Adapter_TouchEnd_3.md) | Finishes a multi touch operation on the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchEnd(Int32, Int32)](M_Ranorex_Adapter_TouchEnd_5.md) | Finishes a multi touch operation on the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchEnd(Location, Duration)](M_Ranorex_Adapter_TouchEnd_1.md) | Finishes a multi touch operation on the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchEnd(Int32, Location, Duration)](M_Ranorex_Adapter_TouchEnd_4.md) | Finishes a multi touch operation on the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchEndWithoutBoundsCheck(Location)](M_Ranorex_Adapter_TouchEndWithoutBoundsCheck.md) | Finishes a multi touch operation on the adapter, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchEndWithoutBoundsCheck(Double, Double)](M_Ranorex_Adapter_TouchEndWithoutBoundsCheck_2.md) | Finishes a multi touch operation on the adapter, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchEndWithoutBoundsCheck(Int32, Location)](M_Ranorex_Adapter_TouchEndWithoutBoundsCheck_3.md) | Finishes a multi touch operation on the adapter, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchEndWithoutBoundsCheck(Int32, Int32)](M_Ranorex_Adapter_TouchEndWithoutBoundsCheck_5.md) | Finishes a multi touch operation on the adapter, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchEndWithoutBoundsCheck(Location, Duration)](M_Ranorex_Adapter_TouchEndWithoutBoundsCheck_1.md) | Finishes a multi touch operation on the adapter, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchEndWithoutBoundsCheck(Int32, Location, Duration)](M_Ranorex_Adapter_TouchEndWithoutBoundsCheck_4.md) | Finishes a multi touch operation on the adapter, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchMove(Location)](M_Ranorex_Adapter_TouchMove.md) | Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchMove(Double, Double)](M_Ranorex_Adapter_TouchMove_2.md) | Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchMove(Int32, Location)](M_Ranorex_Adapter_TouchMove_4.md) | Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchMove(Int32, Int32)](M_Ranorex_Adapter_TouchMove_6.md) | Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchMove(Location, Duration)](M_Ranorex_Adapter_TouchMove_1.md) | Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchMove(Double, Double, Duration)](M_Ranorex_Adapter_TouchMove_3.md) | Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchMove(Int32, Location, Duration)](M_Ranorex_Adapter_TouchMove_5.md) | Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchMove(Int32, Int32, Duration)](M_Ranorex_Adapter_TouchMove_7.md) | Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchMoveWithoutBoundsCheck(Location)](M_Ranorex_Adapter_TouchMoveWithoutBoundsCheck.md) | Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchMoveWithoutBoundsCheck(Double, Double)](M_Ranorex_Adapter_TouchMoveWithoutBoundsCheck_2.md) | Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchMoveWithoutBoundsCheck(Int32, Location)](M_Ranorex_Adapter_TouchMoveWithoutBoundsCheck_4.md) | Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchMoveWithoutBoundsCheck(Int32, Int32)](M_Ranorex_Adapter_TouchMoveWithoutBoundsCheck_6.md) | Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchMoveWithoutBoundsCheck(Location, Duration)](M_Ranorex_Adapter_TouchMoveWithoutBoundsCheck_1.md) | Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchMoveWithoutBoundsCheck(Double, Double, Duration)](M_Ranorex_Adapter_TouchMoveWithoutBoundsCheck_3.md) | Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchMoveWithoutBoundsCheck(Int32, Location, Duration)](M_Ranorex_Adapter_TouchMoveWithoutBoundsCheck_5.md) | Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchMoveWithoutBoundsCheck(Int32, Int32, Duration)](M_Ranorex_Adapter_TouchMoveWithoutBoundsCheck_7.md) | Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchStart(Location)](M_Ranorex_Adapter_TouchStart.md) | Performs a touch start action on the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchStart(Double, Double)](M_Ranorex_Adapter_TouchStart_1.md) | Begins a multi touch operation on the adapter. Multi touch operations can be used to compose more complex touch gestures. E.g. a swipe from left to right could be composed in the following way: [Copy](#) adapter.TouchStart(Location.Left); adapter.TouchEnd(Location.Right); Useful multitouch operations always have the form 1 TouchStart 0-N TouchMove 1 TouchEnd (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchStart(Int32, Location)](M_Ranorex_Adapter_TouchStart_2.md) | Performs a touch start action on the adapter. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchStart(Int32, Int32)](M_Ranorex_Adapter_TouchStart_3.md) | Begins a multi touch operation on the adapter. Multi touch operations can be used to compose more complex touch gestures. E.g. a swipe from left to right could be composed in the following way: [Copy](#) adapter.TouchStart(Location.Left); adapter.TouchEnd(Location.Right); Useful multitouch operations always have the form 1 TouchStart 0-N TouchMove 1 TouchEnd (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchStartWithoutBoundsCheck(Location)](M_Ranorex_Adapter_TouchStartWithoutBoundsCheck.md) | Performs a touch start action on the adapter, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchStartWithoutBoundsCheck(Double, Double)](M_Ranorex_Adapter_TouchStartWithoutBoundsCheck_1.md) | Begins a multi touch operation on the adapter, without reporting a warning if the location is outside the element. Multi touch operations can be used to compose more complex touch gestures. E.g. a swipe from left to right could be composed in the following way: [Copy](#) adapter.TouchStart(Location.Left); adapter.TouchEnd(Location.Right); Useful multitouch operations always have the form 1 TouchStart 0-N TouchMove 1 TouchEnd (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchStartWithoutBoundsCheck(Int32, Location)](M_Ranorex_Adapter_TouchStartWithoutBoundsCheck_2.md) | Performs a touch start action on the adapter, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchStartWithoutBoundsCheck(Int32, Int32)](M_Ranorex_Adapter_TouchStartWithoutBoundsCheck_3.md) | Begins a multi touch operation on the adapter, without reporting a warning if the location is outside the element. Multi touch operations can be used to compose more complex touch gestures. E.g. a swipe from left to right could be composed in the following way: [Copy](#) adapter.TouchStart(Location.Left); adapter.TouchEnd(Location.Right); Useful multitouch operations always have the form 1 TouchStart 0-N TouchMove 1 TouchEnd (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchWithoutBoundsCheck(Location)](M_Ranorex_Adapter_TouchWithoutBoundsCheck.md) | Performs a touch action on the adapter, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchWithoutBoundsCheck(Double, Double)](M_Ranorex_Adapter_TouchWithoutBoundsCheck_2.md) | Performs a touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchWithoutBoundsCheck(Int32, Int32)](M_Ranorex_Adapter_TouchWithoutBoundsCheck_5.md) | Performs a touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchWithoutBoundsCheck(Location, Duration)](M_Ranorex_Adapter_TouchWithoutBoundsCheck_1.md) | Performs a touch action on the adapter, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchWithoutBoundsCheck(Double, Double, Duration)](M_Ranorex_Adapter_TouchWithoutBoundsCheck_3.md) | Performs a touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchWithoutBoundsCheck(Int32, Location, Duration)](M_Ranorex_Adapter_TouchWithoutBoundsCheck_4.md) | Performs a touch action on the adapter, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TouchWithoutBoundsCheck(Int32, Int32, Duration)](M_Ranorex_Adapter_TouchWithoutBoundsCheck_6.md) | Performs a touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TryFindSingle(RxPath, Element )](M_Ranorex_Adapter_TryFindSingle.md) | Tries to apply a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Adapter_Element.md). (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TryFindSingle(RxPath, Duration, Element )](M_Ranorex_Adapter_TryFindSingle_1.md) | Tries to apply a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Adapter_Element.md). (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TryFindSingle T (RxPath, T )](M_Ranorex_Adapter_TryFindSingle__1_1.md) | Tries to apply a Ranorex Path to the adapter, returning a specific adapter type (e.g. Role or Capability). (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [TryFindSingle T (RxPath, Duration, T )](M_Ranorex_Adapter_TryFindSingle__1.md) | Tries to apply a Ranorex Path to the adapter, returning a specific adapter type (e.g. Role or Capability). (Inherited from [Adapter](T_Ranorex_Adapter.md).) |
| | [WaitForDocumentLoaded ](M_Ranorex_WebDocument_WaitForDocumentLoaded.md) | Waits until the document is loaded. |
| | [WaitForDocumentLoaded(Duration)](M_Ranorex_WebDocument_WaitForDocumentLoaded_1.md) | Waits until the document is loaded or the timeout has expired. |

 Top Operators 
| | Name | Description |
|---|---|---|
| | [ (String to WebDocument)](M_Ranorex_WebDocument_op_Implicit_1.md) | Implicitly converts a string to an instance of this class by searching the root. |
| | [ (Element to WebDocument)](M_Ranorex_WebDocument_op_Implicit.md) | Implicitly converts an [Element](../Ranorex.Core/T_Ranorex_Core_Element.md) to an instance of this class. |

 Top See Also 
#### Reference
 Ranorex Namespace