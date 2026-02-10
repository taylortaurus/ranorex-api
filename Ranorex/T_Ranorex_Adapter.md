# Adapter Class

> **Summary:** The base class for all role and capability adapters.


| | Adapter Class |
|---|---|

 
> **Summary:** The base class for all role and capability adapters.
 Inheritance Hierarchy System Object 
 Ranorex Adapter 
 More... Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic abstract class Adapter : IAdapterPublic MustInherit Class Adapter
	Implements IAdapter
```

 
The Adapter type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [Adapter ](M_Ranorex_Adapter__ctor.md) | Creates a new instance that has no [Element](P_Ranorex_Adapter_Element.md) assigned to it. This constructor is used internally by the Ranorex Core Framework for performance issues! |
| | [Adapter(Element)](M_Ranorex_Adapter__ctor_1.md) | Checks if the element provides the required capabilities for this adapter. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Children](P_Ranorex_Adapter_Children.md) | Gets the immediate children of this adapter. |
| | [DefaultSearchTimeout](P_Ranorex_Adapter_DefaultSearchTimeout.md) | The timeout used when adapters are searched by assigning a path to an adapter variable (implicit cast operator). |
| | [DefaultUseEnsureVisible](P_Ranorex_Adapter_DefaultUseEnsureVisible.md) | Gets or sets the default value for the [UseEnsureVisible](P_Ranorex_Adapter_UseEnsureVisible.md) property. |
| | [Element](P_Ranorex_Adapter_Element.md) | The element associated with this adapter. |
| | [Enabled](P_Ranorex_Adapter_Enabled.md) | True if the element is enabled. |
| | [FlavorName](P_Ranorex_Adapter_FlavorName.md) | The name of the flavor this element belongs to. |
| | [HasFocus](P_Ranorex_Adapter_HasFocus.md) | True if the element has the focus. |
| | [IsSnapshot](P_Ranorex_Adapter_IsSnapshot.md) | Gets a value indicating whether this instance is a snapshot. |
| | [Parent](P_Ranorex_Adapter_Parent.md) | Gets the parent of this adapter. |
| | [RequiredCapabilities](P_Ranorex_Adapter_RequiredCapabilities.md) | Implemented by the derived class. |
| | [ScreenRectangle](P_Ranorex_Adapter_ScreenRectangle.md) | The bounding rectangle of the element in screen coordinates. |
| | [TimeoutFactor](P_Ranorex_Adapter_TimeoutFactor.md) | Gets or sets a value that all timeouts of find operations are multiplied with. |
| | [UseEnsureVisible](P_Ranorex_Adapter_UseEnsureVisible.md) | Gets or sets a value indicating whether [EnsureVisible ](M_Ranorex_Adapter_EnsureVisible.md) should be called before [Click ](M_Ranorex_Adapter_Click.md), [DoubleClick ](M_Ranorex_Adapter_DoubleClick.md), or [MoveTo ](M_Ranorex_Adapter_MoveTo.md) actions on this adapter instance. |
| | [Valid](P_Ranorex_Adapter_Valid.md) | Returns true if the element is believed to be valid. |
| | [Visible](P_Ranorex_Adapter_Visible.md) | True if the element is visible. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [As T ](M_Ranorex_Adapter_As__1.md) | Returns an adapter of the specified type for the underlying element of the current adapter. |
| | [CaptureCompressedImage](M_Ranorex_Adapter_CaptureCompressedImage.md) | Captures a PNG image of the element. |
| | [Click ](M_Ranorex_Adapter_Click.md) | Clicks on the adapter with the left mouse button. |
| | [Click(MouseButtons)](M_Ranorex_Adapter_Click_6.md) | Clicks on the adapter with the specified mouse buttons. |
| | [Click(Duration)](M_Ranorex_Adapter_Click_1.md) | Clicks on the adapter with the left mouse button. |
| | [Click(Location)](M_Ranorex_Adapter_Click_2.md) | Clicks on the adapter at the specified location. |
| | [Click(Int32, Duration)](M_Ranorex_Adapter_Click_5.md) | Clicks on the adapter with the left mouse button the specified number of times . |
| | [Click(MouseButtons, Duration)](M_Ranorex_Adapter_Click_7.md) | Clicks on the adapter with the specified mouse buttons. |
| | [Click(MouseButtons, Location)](M_Ranorex_Adapter_Click_8.md) | Clicks on the adapter with the specified mouse buttons at a specific location location . |
| | [Click(Location, Duration)](M_Ranorex_Adapter_Click_3.md) | Clicks on the adapter at a specific location. |
| | [Click(MouseButtons, Location, Duration)](M_Ranorex_Adapter_Click_9.md) | Clicks on the adapter with the specified mouse buttons at a given location. |
| | [Click(MouseButtons, Int32, Duration)](M_Ranorex_Adapter_Click_11.md) | Clicks on the adapter with the specified mouse buttons the specified number of times . |
| | [Click(Location, Int32, Duration)](M_Ranorex_Adapter_Click_4.md) | Clicks on the adapter at a specific location, with the left mouse button, the specified number of times . |
| | [Click(MouseButtons, Location, Int32, Duration)](M_Ranorex_Adapter_Click_10.md) | Clicks at the specified location relative to the adapter with the specified mouse buttons the specified number of times . |
| | [ClickWithoutBoundsCheck(Location)](M_Ranorex_Adapter_ClickWithoutBoundsCheck.md) | Clicks on the adapter at the specified location, without reporting a warning if the location is outside the element. |
| | [ClickWithoutBoundsCheck(MouseButtons, Location)](M_Ranorex_Adapter_ClickWithoutBoundsCheck_3.md) | Clicks on the adapter with the specified mouse buttons at a specific location location , without reporting a warning if the location is outside the element. |
| | [ClickWithoutBoundsCheck(Location, Duration)](M_Ranorex_Adapter_ClickWithoutBoundsCheck_1.md) | Clicks on the adapter at a specific location, without reporting a warning if the location is outside the element. |
| | [ClickWithoutBoundsCheck(MouseButtons, Location, Duration)](M_Ranorex_Adapter_ClickWithoutBoundsCheck_4.md) | Clicks on the adapter with the specified mouse buttons at a given location, without reporting a warning if the location is outside the element. |
| | [ClickWithoutBoundsCheck(Location, Int32, Duration)](M_Ranorex_Adapter_ClickWithoutBoundsCheck_2.md) | Clicks on the adapter at a specific location, with the left mouse button, the specified number of times , without reporting a warning if the location is outside the element. |
| | [ClickWithoutBoundsCheck(MouseButtons, Location, Int32, Duration)](M_Ranorex_Adapter_ClickWithoutBoundsCheck_5.md) | Clicks at the specified location relative to the adapter with the specified mouse buttons the specified number of times , without reporting a warning if the location is outside the element. |
| | [Create(Type, Element)](M_Ranorex_Adapter_Create.md) | Constructs an adapter of a specific type for a given element. |
| | [Create T (Element)](M_Ranorex_Adapter_Create__1.md) | Constructs an adapter of a specific type for a given element. |
| | [DoubleClick ](M_Ranorex_Adapter_DoubleClick.md) | DoubleClicks on the adapter with the left mouse button. |
| | [DoubleClick(MouseButtons)](M_Ranorex_Adapter_DoubleClick_4.md) | DoubleClicks on the adapter with the specified mouse buttons. |
| | [DoubleClick(Duration)](M_Ranorex_Adapter_DoubleClick_1.md) | DoubleClicks on the adapter with the left mouse button. |
| | [DoubleClick(Location)](M_Ranorex_Adapter_DoubleClick_2.md) | DoubleClicks on the adapter with the left mouse button at a specific location location . |
| | [DoubleClick(MouseButtons, Duration)](M_Ranorex_Adapter_DoubleClick_5.md) | DoubleClicks on the adapter with the specified mouse buttons. |
| | [DoubleClick(MouseButtons, Location)](M_Ranorex_Adapter_DoubleClick_6.md) | DoubleClicks on the adapter with the specified mouse buttons at a specific location location . |
| | [DoubleClick(Location, Duration)](M_Ranorex_Adapter_DoubleClick_3.md) | DoubleClicks on the adapter at a specific location. |
| | [DoubleClick(MouseButtons, Location, Duration)](M_Ranorex_Adapter_DoubleClick_7.md) | DoubleClicks on the adapter with the specified mouse buttons at a given location. |
| | [DoubleClickWithoutBoundsCheck(Location)](M_Ranorex_Adapter_DoubleClickWithoutBoundsCheck.md) | DoubleClicks on the adapter with the left mouse button at a specific location location , without reporting a warning if the location is outside the element. |
| | [DoubleClickWithoutBoundsCheck(MouseButtons, Location)](M_Ranorex_Adapter_DoubleClickWithoutBoundsCheck_2.md) | DoubleClicks on the adapter with the specified mouse buttons at a specific location location , without reporting a warning if the location is outside the element. |
| | [DoubleClickWithoutBoundsCheck(Location, Duration)](M_Ranorex_Adapter_DoubleClickWithoutBoundsCheck_1.md) | DoubleClicks on the adapter at a specific location, without reporting a warning if the location is outside the element. |
| | [DoubleClickWithoutBoundsCheck(MouseButtons, Location, Duration)](M_Ranorex_Adapter_DoubleClickWithoutBoundsCheck_3.md) | DoubleClicks on the adapter with the specified mouse buttons at a given location, without reporting a warning if the location is outside the element. |
| | [DoubleTap ](M_Ranorex_Adapter_DoubleTap.md) | Performs a double tap action on the adapter. |
| | [DoubleTap(Location)](M_Ranorex_Adapter_DoubleTap_1.md) | Performs a double tap action on the adapter with the specified location. |
| | [DoubleTap(Double, Double)](M_Ranorex_Adapter_DoubleTap_2.md) | Performs a double tap action on the adapter with the specified location. |
| | [DoubleTap(Int32, Int32)](M_Ranorex_Adapter_DoubleTap_3.md) | Performs a double tap action on the adapter with the specified location. |
| | [DoubleTapWithoutBoundsCheck(Location)](M_Ranorex_Adapter_DoubleTapWithoutBoundsCheck.md) | Performs a double tap action on the adapter with the specified location, without reporting a warning if the location is outside the element. |
| | [DoubleTapWithoutBoundsCheck(Double, Double)](M_Ranorex_Adapter_DoubleTapWithoutBoundsCheck_1.md) | Performs a double tap action on the adapter with the specified location, without reporting a warning if the location is outside the element. |
| | [DoubleTapWithoutBoundsCheck(Int32, Int32)](M_Ranorex_Adapter_DoubleTapWithoutBoundsCheck_2.md) | Performs a double tap action on the adapter with the specified location, without reporting a warning if the location is outside the element. |
| | [EnsureVisible](M_Ranorex_Adapter_EnsureVisible.md) | Ensures that the element is visible to the user. This is usually accomplished by bringing the element or one of its ancestors to foreground. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Filter T ](M_Ranorex_Adapter_Filter__1.md) | Filters the given element list by the specified adapter type. The returned adapter list correspond to the elements that could be converted to the specified adapter type. |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Find(RxPath)](M_Ranorex_Adapter_Find.md) | Applies a Ranorex Path to the adapter, returning all elements which match the path. |
| | [Find(RxPath, Duration)](M_Ranorex_Adapter_Find_1.md) | Applies a Ranorex Path to the adapter, returning all elements which match the path. |
| | [Find T (RxPath)](M_Ranorex_Adapter_Find__1.md) | Applies a Ranorex Path to the adapter, returning instances of a specific adapter type (e.g. Role or Capability). |
| | [Find T (RxPath, Duration)](M_Ranorex_Adapter_Find__1_1.md) | Applies a Ranorex Path to the adapter, returning instances of a specific adapter type (e.g. Role or Capability). |
| | [FindChild T ](M_Ranorex_Adapter_FindChild__1.md) | Finds an immediate child element of the given capability adapter type. |
| | [FindChild T (String)](M_Ranorex_Adapter_FindChild__1_1.md) | **Obsolete. ** Finds an immediate child element of the given capability adapter type with a specific label. |
| | [FindChildren T ](M_Ranorex_Adapter_FindChildren__1.md) | Finds immediate child elements of the given capability adapter type. |
| | [FindChildren T (String)](M_Ranorex_Adapter_FindChildren__1_1.md) | **Obsolete. ** Finds immediate child elements of the given capability adapter type with a specific label. |
| | [FindDescendant T ](M_Ranorex_Adapter_FindDescendant__1.md) | Finds a descendant of the given capability adapter type. |
| | [FindDescendant T (String)](M_Ranorex_Adapter_FindDescendant__1_1.md) | **Obsolete. ** Finds a descendant of the given capability adapter type with a specific label. |
| | [FindDescendants T ](M_Ranorex_Adapter_FindDescendants__1.md) | Finds all descendants of the given capability adapter type. |
| | [FindDescendants T (String)](M_Ranorex_Adapter_FindDescendants__1_1.md) | **Obsolete. ** Finds all descendants of the given capability adapter type with a specific label. |
| | [FindSingle(RxPath)](M_Ranorex_Adapter_FindSingle.md) | Applies a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Adapter_Element.md). |
| | [FindSingle(RxPath, Duration)](M_Ranorex_Adapter_FindSingle_1.md) | Applies a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Adapter_Element.md). |
| | [FindSingle T (RxPath)](M_Ranorex_Adapter_FindSingle__1.md) | Applies a Ranorex Path to the adapter, returning a specific adapter type (e.g. Role or Capability). |
| | [FindSingle T (RxPath, Duration)](M_Ranorex_Adapter_FindSingle__1_1.md) | Applies a Ranorex Path to the adapter, returning a specific adapter type (e.g. Role or Capability). |
| | [Focus](M_Ranorex_Adapter_Focus.md) | Tries to set the focus on the element. |
| | [GetAttributeValue T ](M_Ranorex_Adapter_GetAttributeValue__1.md) | Gets an attribute value using a generic return type. |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetPath ](M_Ranorex_Adapter_GetPath.md) | Builds an absolute RxPath to the element, using the 'Default' path-build mode. |
| | [GetPath(PathBuildMode)](M_Ranorex_Adapter_GetPath_1.md) | Builds an absolute RxPath to the element. |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ListToSingleOrNull T ](M_Ranorex_Adapter_ListToSingleOrNull__1.md) | Returns the first item in the list or null if the list is empty. |
| | [LongTouch ](M_Ranorex_Adapter_LongTouch.md) | Performs a long touch action on the adapter. |
| | [LongTouch(Duration)](M_Ranorex_Adapter_LongTouch_1.md) | Performs a long touch action on the adapter. |
| | [LongTouch(Location)](M_Ranorex_Adapter_LongTouch_2.md) | Performs a long touch action on the adapter with the specified location. |
| | [LongTouch(Double, Double)](M_Ranorex_Adapter_LongTouch_4.md) | Performs a long touch action on the adapter with the specified location. |
| | [LongTouch(Int32, Int32)](M_Ranorex_Adapter_LongTouch_6.md) | Performs a long touch action on the adapter with the specified location. |
| | [LongTouch(Location, Duration)](M_Ranorex_Adapter_LongTouch_3.md) | Performs a long touch action on the adapter with the specified location. |
| | [LongTouch(Double, Double, Duration)](M_Ranorex_Adapter_LongTouch_5.md) | Performs a long touch action on the adapter with the specified location. |
| | [LongTouch(Int32, Int32, Duration)](M_Ranorex_Adapter_LongTouch_7.md) | Performs a long touch action on the adapter with the specified location. |
| | [LongTouchWithoutBoundsCheck(Location)](M_Ranorex_Adapter_LongTouchWithoutBoundsCheck.md) | Performs a long touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. |
| | [LongTouchWithoutBoundsCheck(Double, Double)](M_Ranorex_Adapter_LongTouchWithoutBoundsCheck_2.md) | Performs a long touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. |
| | [LongTouchWithoutBoundsCheck(Int32, Int32)](M_Ranorex_Adapter_LongTouchWithoutBoundsCheck_4.md) | Performs a long touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. |
| | [LongTouchWithoutBoundsCheck(Location, Duration)](M_Ranorex_Adapter_LongTouchWithoutBoundsCheck_1.md) | Performs a long touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. |
| | [LongTouchWithoutBoundsCheck(Double, Double, Duration)](M_Ranorex_Adapter_LongTouchWithoutBoundsCheck_3.md) | Performs a long touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. |
| | [LongTouchWithoutBoundsCheck(Int32, Int32, Duration)](M_Ranorex_Adapter_LongTouchWithoutBoundsCheck_5.md) | Performs a long touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MoveTo ](M_Ranorex_Adapter_MoveTo.md) | Moves the mouse to the adapter. |
| | [MoveTo(Duration)](M_Ranorex_Adapter_MoveTo_1.md) | Moves the mouse to the adapter. |
| | [MoveTo(Location)](M_Ranorex_Adapter_MoveTo_2.md) | Moves the mouse to the specified location in the adapter. |
| | [MoveTo(Location, Duration)](M_Ranorex_Adapter_MoveTo_3.md) | Moves the mouse to the specified location in the adapter. |
| | [MoveToWithoutBoundsCheck(Location)](M_Ranorex_Adapter_MoveToWithoutBoundsCheck.md) | Moves the mouse to the specified location in the adapter, without reporting a warning if the location is outside the element. |
| | [MoveToWithoutBoundsCheck(Location, Duration)](M_Ranorex_Adapter_MoveToWithoutBoundsCheck_1.md) | Moves the mouse to the specified location in the adapter, without reporting a warning if the location is outside the element. |
| | [PressKeys(String)](M_Ranorex_Adapter_PressKeys.md) | Tries to set focus to the adapter and then presses the keys specified by sequence . |
| | [PressKeys(String, Duration)](M_Ranorex_Adapter_PressKeys_1.md) | Tries to set focus to the adapter and then presses the keys specified by sequence . |
| | [Swipe(GestureDirection, Distance)](M_Ranorex_Adapter_Swipe.md) | Performs a 'Swipe' operation that starts on the center point of the element with a specific direction. |
| | [Swipe(Location, GestureDirection, Distance, Duration, Int32)](M_Ranorex_Adapter_Swipe_1.md) | Performs a 'Swipe' operations that starts at the point of the element specified by location. |
| | [SwipeWithoutBoundsCheck](M_Ranorex_Adapter_SwipeWithoutBoundsCheck.md) | Performs a 'Swipe' operations that starts at the point of the element specified by location, without reporting a warning if the location is outside the element. |
| | [ToString](M_Ranorex_Adapter_ToString.md) | Returns a [String](https://docs.microsoft.com/dotnet/api/system.string) that represents the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Overrides [Object ToString ](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString).) |
| | [Touch ](M_Ranorex_Adapter_Touch.md) | Performs a touch action on the adapter. |
| | [Touch(Duration)](M_Ranorex_Adapter_Touch_1.md) | Performs a touch action on the adapter. |
| | [Touch(Location)](M_Ranorex_Adapter_Touch_2.md) | Performs a touch action on the adapter. |
| | [Touch(Double, Double)](M_Ranorex_Adapter_Touch_4.md) | Performs a touch action on the adapter with the specified location. |
| | [Touch(Int32, Int32)](M_Ranorex_Adapter_Touch_7.md) | Performs a touch action on the adapter with the specified location. |
| | [Touch(Location, Duration)](M_Ranorex_Adapter_Touch_3.md) | Performs a touch action on the adapter. |
| | [Touch(Double, Double, Duration)](M_Ranorex_Adapter_Touch_5.md) | Performs a touch action on the adapter with the specified location. |
| | [Touch(Int32, Location, Duration)](M_Ranorex_Adapter_Touch_6.md) | Performs a touch action on the adapter. |
| | [Touch(Int32, Int32, Duration)](M_Ranorex_Adapter_Touch_8.md) | Performs a touch action on the adapter with the specified location. |
| | [TouchEnd(Location)](M_Ranorex_Adapter_TouchEnd.md) | Finishes a multi touch operation on the adapter. |
| | [TouchEnd(Double, Double)](M_Ranorex_Adapter_TouchEnd_2.md) | Finishes a multi touch operation on the adapter. |
| | [TouchEnd(Int32, Location)](M_Ranorex_Adapter_TouchEnd_3.md) | Finishes a multi touch operation on the adapter. |
| | [TouchEnd(Int32, Int32)](M_Ranorex_Adapter_TouchEnd_5.md) | Finishes a multi touch operation on the adapter. |
| | [TouchEnd(Location, Duration)](M_Ranorex_Adapter_TouchEnd_1.md) | Finishes a multi touch operation on the adapter. |
| | [TouchEnd(Int32, Location, Duration)](M_Ranorex_Adapter_TouchEnd_4.md) | Finishes a multi touch operation on the adapter. |
| | [TouchEndWithoutBoundsCheck(Location)](M_Ranorex_Adapter_TouchEndWithoutBoundsCheck.md) | Finishes a multi touch operation on the adapter, without reporting a warning if the location is outside the element. |
| | [TouchEndWithoutBoundsCheck(Double, Double)](M_Ranorex_Adapter_TouchEndWithoutBoundsCheck_2.md) | Finishes a multi touch operation on the adapter, without reporting a warning if the location is outside the element. |
| | [TouchEndWithoutBoundsCheck(Int32, Location)](M_Ranorex_Adapter_TouchEndWithoutBoundsCheck_3.md) | Finishes a multi touch operation on the adapter, without reporting a warning if the location is outside the element. |
| | [TouchEndWithoutBoundsCheck(Int32, Int32)](M_Ranorex_Adapter_TouchEndWithoutBoundsCheck_5.md) | Finishes a multi touch operation on the adapter, without reporting a warning if the location is outside the element. |
| | [TouchEndWithoutBoundsCheck(Location, Duration)](M_Ranorex_Adapter_TouchEndWithoutBoundsCheck_1.md) | Finishes a multi touch operation on the adapter, without reporting a warning if the location is outside the element. |
| | [TouchEndWithoutBoundsCheck(Int32, Location, Duration)](M_Ranorex_Adapter_TouchEndWithoutBoundsCheck_4.md) | Finishes a multi touch operation on the adapter, without reporting a warning if the location is outside the element. |
| | [TouchMove(Location)](M_Ranorex_Adapter_TouchMove.md) | Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed. |
| | [TouchMove(Double, Double)](M_Ranorex_Adapter_TouchMove_2.md) | Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed. |
| | [TouchMove(Int32, Location)](M_Ranorex_Adapter_TouchMove_4.md) | Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed. |
| | [TouchMove(Int32, Int32)](M_Ranorex_Adapter_TouchMove_6.md) | Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed. |
| | [TouchMove(Location, Duration)](M_Ranorex_Adapter_TouchMove_1.md) | Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed. |
| | [TouchMove(Double, Double, Duration)](M_Ranorex_Adapter_TouchMove_3.md) | Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed. |
| | [TouchMove(Int32, Location, Duration)](M_Ranorex_Adapter_TouchMove_5.md) | Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed. |
| | [TouchMove(Int32, Int32, Duration)](M_Ranorex_Adapter_TouchMove_7.md) | Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed. |
| | [TouchMoveWithoutBoundsCheck(Location)](M_Ranorex_Adapter_TouchMoveWithoutBoundsCheck.md) | Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed. |
| | [TouchMoveWithoutBoundsCheck(Double, Double)](M_Ranorex_Adapter_TouchMoveWithoutBoundsCheck_2.md) | Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed. |
| | [TouchMoveWithoutBoundsCheck(Int32, Location)](M_Ranorex_Adapter_TouchMoveWithoutBoundsCheck_4.md) | Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed. |
| | [TouchMoveWithoutBoundsCheck(Int32, Int32)](M_Ranorex_Adapter_TouchMoveWithoutBoundsCheck_6.md) | Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed. |
| | [TouchMoveWithoutBoundsCheck(Location, Duration)](M_Ranorex_Adapter_TouchMoveWithoutBoundsCheck_1.md) | Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed. |
| | [TouchMoveWithoutBoundsCheck(Double, Double, Duration)](M_Ranorex_Adapter_TouchMoveWithoutBoundsCheck_3.md) | Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed. |
| | [TouchMoveWithoutBoundsCheck(Int32, Location, Duration)](M_Ranorex_Adapter_TouchMoveWithoutBoundsCheck_5.md) | Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed. |
| | [TouchMoveWithoutBoundsCheck(Int32, Int32, Duration)](M_Ranorex_Adapter_TouchMoveWithoutBoundsCheck_7.md) | Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed. |
| | [TouchStart(Location)](M_Ranorex_Adapter_TouchStart.md) | Performs a touch start action on the adapter. |
| | [TouchStart(Double, Double)](M_Ranorex_Adapter_TouchStart_1.md) | Begins a multi touch operation on the adapter. Multi touch operations can be used to compose more complex touch gestures. E.g. a swipe from left to right could be composed in the following way: [Copy](#) adapter.TouchStart(Location.Left); adapter.TouchEnd(Location.Right); Useful multitouch operations always have the form 1 TouchStart 0-N TouchMove 1 TouchEnd |
| | [TouchStart(Int32, Location)](M_Ranorex_Adapter_TouchStart_2.md) | Performs a touch start action on the adapter. |
| | [TouchStart(Int32, Int32)](M_Ranorex_Adapter_TouchStart_3.md) | Begins a multi touch operation on the adapter. Multi touch operations can be used to compose more complex touch gestures. E.g. a swipe from left to right could be composed in the following way: [Copy](#) adapter.TouchStart(Location.Left); adapter.TouchEnd(Location.Right); Useful multitouch operations always have the form 1 TouchStart 0-N TouchMove 1 TouchEnd |
| | [TouchStartWithoutBoundsCheck(Location)](M_Ranorex_Adapter_TouchStartWithoutBoundsCheck.md) | Performs a touch start action on the adapter, without reporting a warning if the location is outside the element. |
| | [TouchStartWithoutBoundsCheck(Double, Double)](M_Ranorex_Adapter_TouchStartWithoutBoundsCheck_1.md) | Begins a multi touch operation on the adapter, without reporting a warning if the location is outside the element. Multi touch operations can be used to compose more complex touch gestures. E.g. a swipe from left to right could be composed in the following way: [Copy](#) adapter.TouchStart(Location.Left); adapter.TouchEnd(Location.Right); Useful multitouch operations always have the form 1 TouchStart 0-N TouchMove 1 TouchEnd |
| | [TouchStartWithoutBoundsCheck(Int32, Location)](M_Ranorex_Adapter_TouchStartWithoutBoundsCheck_2.md) | Performs a touch start action on the adapter, without reporting a warning if the location is outside the element. |
| | [TouchStartWithoutBoundsCheck(Int32, Int32)](M_Ranorex_Adapter_TouchStartWithoutBoundsCheck_3.md) | Begins a multi touch operation on the adapter, without reporting a warning if the location is outside the element. Multi touch operations can be used to compose more complex touch gestures. E.g. a swipe from left to right could be composed in the following way: [Copy](#) adapter.TouchStart(Location.Left); adapter.TouchEnd(Location.Right); Useful multitouch operations always have the form 1 TouchStart 0-N TouchMove 1 TouchEnd |
| | [TouchWithoutBoundsCheck(Location)](M_Ranorex_Adapter_TouchWithoutBoundsCheck.md) | Performs a touch action on the adapter, without reporting a warning if the location is outside the element. |
| | [TouchWithoutBoundsCheck(Double, Double)](M_Ranorex_Adapter_TouchWithoutBoundsCheck_2.md) | Performs a touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. |
| | [TouchWithoutBoundsCheck(Int32, Int32)](M_Ranorex_Adapter_TouchWithoutBoundsCheck_5.md) | Performs a touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. |
| | [TouchWithoutBoundsCheck(Location, Duration)](M_Ranorex_Adapter_TouchWithoutBoundsCheck_1.md) | Performs a touch action on the adapter, without reporting a warning if the location is outside the element. |
| | [TouchWithoutBoundsCheck(Double, Double, Duration)](M_Ranorex_Adapter_TouchWithoutBoundsCheck_3.md) | Performs a touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. |
| | [TouchWithoutBoundsCheck(Int32, Location, Duration)](M_Ranorex_Adapter_TouchWithoutBoundsCheck_4.md) | Performs a touch action on the adapter, without reporting a warning if the location is outside the element. |
| | [TouchWithoutBoundsCheck(Int32, Int32, Duration)](M_Ranorex_Adapter_TouchWithoutBoundsCheck_6.md) | Performs a touch action on the adapter with the specified location, without reporting a warning if the location is outside the element. |
| | [TryCreate(Type, Element, Adapter )](M_Ranorex_Adapter_TryCreate.md) | Tries to construct an adapter of a specific type for a given element. |
| | [TryCreate T (Element, T )](M_Ranorex_Adapter_TryCreate__1.md) | Tries to construct an adapter of a specific type for a given element. |
| | [TryFindSingle(RxPath, Element )](M_Ranorex_Adapter_TryFindSingle.md) | Tries to apply a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Adapter_Element.md). |
| | [TryFindSingle(RxPath, Duration, Element )](M_Ranorex_Adapter_TryFindSingle_1.md) | Tries to apply a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Adapter_Element.md). |
| | [TryFindSingle T (RxPath, T )](M_Ranorex_Adapter_TryFindSingle__1_1.md) | Tries to apply a Ranorex Path to the adapter, returning a specific adapter type (e.g. Role or Capability). |
| | [TryFindSingle T (RxPath, Duration, T )](M_Ranorex_Adapter_TryFindSingle__1.md) | Tries to apply a Ranorex Path to the adapter, returning a specific adapter type (e.g. Role or Capability). |

 Top Operators 
| | Name | Description |
|---|---|---|
| | [ (Adapter to Element)](M_Ranorex_Adapter_op_Implicit.md) | Converts the adapter to an [Element](P_Ranorex_Adapter_Element.md) by returning the underlying element. |

 Top See Also 
#### Reference
 Ranorex Namespace Inheritance Hierarchy System Object 
 Ranorex Adapter 
 Ranorex Accessible 
 Ranorex AccessibleTreeItem 
 Ranorex AirWindow 
 Ranorex AltGlyphDefTag 
 Ranorex AltGlyphItemTag 
 Ranorex AltGlyphTag 
 Ranorex AndroidApp 
 Ranorex AndroidElement 
 Ranorex AnimateColorTag 
 Ranorex AnimateMotionTag 
 Ranorex AnimateTag 
 Ranorex AnimateTransformTag 
 Ranorex Button 
 Ranorex CefWebDocument 
 Ranorex CefWebDocumentDebug 
 Ranorex CefWebElement 
 Ranorex Cell 
 Ranorex Checkable 
 Ranorex CheckBox 
 Ranorex CircleTag 
 Ranorex ClipPathTag 
 Ranorex ColorProfileTag 
 Ranorex Column 
 Ranorex ComboBox 
 Ranorex Container 
 Ranorex ContextMenu 
 Ranorex Control 
 Ranorex ControlNet11 
 Ranorex CursorTag 
 Ranorex DataTag 
 Ranorex DateTime 
 Ranorex DefsTag 
 Ranorex DelphiControl 
 Ranorex DescTag 
 Ranorex Desktop 
 Ranorex DialogTag 
 Ranorex EllipseTag 
 Ranorex ExcelApplication 
 Ranorex ExcelOleObject 
 Ranorex ExcelRange 
 Ranorex ExcelShape 
 Ranorex ExcelWorkBook 
 Ranorex ExcelWorkSheet 
 Ranorex FeBlendTag 
 Ranorex FeColorMatrixTag 
 Ranorex FeComponentTransferTag 
 Ranorex FeCompositeTag 
 Ranorex FeConvolveMatrixTag 
 Ranorex FeDiffuseLightingTag 
 Ranorex FeDisplacementMapTag 
 Ranorex FeDistantLightTag 
 Ranorex FeFloodTag 
 Ranorex FeFuncATag 
 Ranorex FeFuncBTag 
 Ranorex FeFuncGTag 
 Ranorex FeFuncRTag 
 Ranorex FeGaussianBlurTag 
 Ranorex FeImageTag 
 Ranorex FeMergeNodeTag 
 Ranorex FeMergeTag 
 Ranorex FeMorphologyTag 
 Ranorex FeOffsetTag 
 Ranorex FePointLightTag 
 Ranorex FeSpecularLightingTag 
 Ranorex FeSpotLightTag 
 Ranorex FeTileTag 
 Ranorex FeTurbulenceTag 
 Ranorex FilterTag 
 Ranorex FlexDataItem 
 Ranorex FlexElement 
 Ranorex FlexObject 
 Ranorex FontFaceFormatTag 
 Ranorex FontFaceNameTag 
 Ranorex FontFaceSrcTag 
 Ranorex FontFaceTag 
 Ranorex FontFaceUriTag 
 Ranorex ForeignObjectTag 
 Ranorex Form 
 Ranorex GlyphRefTag 
 Ranorex GlyphTag 
 Ranorex Grip 
 Ranorex GTag 
 Ranorex HkernTag 
 Ranorex Host 
 Ranorex ImageTag 
 Ranorex Indicator 
 Ranorex IosApp 
 Ranorex IosElement 
 Ranorex IosPicker 
 Ranorex IosScrollView 
 Ranorex IosSegmentedControl 
 Ranorex IosTable 
 Ranorex JavaApplet 
 Ranorex JavaElement 
 Ranorex JavaItem 
 Ranorex LinearGradientTag 
 Ranorex LineTag 
 Ranorex Link 
 Ranorex List 
 Ranorex ListItem 
 Ranorex MainTag 
 Ranorex MarkerTag 
 Ranorex MaskTag 
 Ranorex MenuBar 
 Ranorex MenuItem 
 Ranorex MetadataTag 
 Ranorex MissingGlyphTag 
 Ranorex MobileApp 
 Ranorex MobileDevice 
 Ranorex MobileForm 
 Ranorex MobileUiElement 
 Ranorex MobileWebDocument 
 Ranorex MpathTag 
 Ranorex NativeItem 
 Ranorex NativeWindow 
 Ranorex NumberPicker 
 Ranorex PathTag 
 Ranorex PatternTag 
 Ranorex Picture 
 Ranorex PictureTag 
 Ranorex PolygonTag 
 Ranorex PolylineTag 
 Ranorex ProgressBar 
 Ranorex QtElement 
 Ranorex QtItem 
 Ranorex QtWindow 
 Ranorex RadialGradientTag 
 Ranorex RadioButton 
 Ranorex RawImage 
 Ranorex RawText 
 Ranorex RawTextBlock 
 Ranorex RectTag 
 Ranorex Row 
 Ranorex SapElement 
 Ranorex SapItem 
 Ranorex SapWindow 
 Ranorex ScrollBar 
 Ranorex Separator 
 Ranorex SetTag 
 Ranorex Slider 
 Ranorex StatusBar 
 Ranorex StopTag 
 Ranorex SvgTag 
 Ranorex SwitchTag 
 Ranorex SymbolTag 
 Ranorex Table 
 Ranorex TabPage 
 Ranorex TabPageList 
 Ranorex TemplateTag 
 Ranorex Text 
 Ranorex TextPathTag 
 Ranorex TextTag 
 Ranorex TitleBar 
 Ranorex ToggleButton 
 Ranorex ToolBar 
 Ranorex ToolTip 
 Ranorex TrackTag 
 Ranorex Tree 
 Ranorex TreeItem 
 Ranorex TrefTag 
 Ranorex TspanTag 
 Ranorex UIAutomation 
 Ranorex UIAutomationInvoke 
 Ranorex UIAutomationRangeValue 
 Ranorex UIAutomationScrollItem 
 Ranorex UIAutomationToggle 
 Ranorex UIAutomationValue 
 Ranorex UIAutomationVirtualizedItem 
 Ranorex Unknown 
 Ranorex UseTag 
 Ranorex ViewTag 
 Ranorex VkernTag 
 Ranorex WebDocument 
 Ranorex WebDriver 
 Ranorex WebDriverDocument 
 Ranorex WebElement 
 Ranorex WindowsApp 
 Ranorex WinformsCoreControl 
 Ranorex WordApplication 
 Ranorex WordDocument 
 Ranorex WpfCoreElement 
 Ranorex WpfCoreGroupElement 
 Ranorex WpfCoreWin32Element 
 Ranorex WpfElement 
 Ranorex WpfGroupElement 
 Ranorex WpfWin32Element 
