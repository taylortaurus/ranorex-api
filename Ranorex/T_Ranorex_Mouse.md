# Mouse Class

> **Summary:** Provides mouse actions and events.


| | Mouse Class |
|---|---|

 
> **Summary:** Provides mouse actions and events.
 Inheritance Hierarchy System Object 
 Ranorex Mouse 
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class MousePublic Class Mouse
```

 
The Mouse type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [Mouse](M_Ranorex_Mouse__ctor.md) | Initializes a new instance of the Mouse class |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Cursor](P_Ranorex_Mouse_Cursor.md) | Returns the currently displayed mouse cursor. |
| | [CursorName](P_Ranorex_Mouse_CursorName.md) | Gets the name of the current mouse [Cursor](P_Ranorex_Mouse_Cursor.md). If the cursor is not a system cursor, but a custom cursor, the name is 'Custom' plus its [Handle](https://docs.microsoft.com/dotnet/api/system.windows.forms.cursor.handle#System_Windows_Forms_Cursor_Handle) value. |
| | [DefaultClickTime](P_Ranorex_Mouse_DefaultClickTime.md) | Gets ors sets the default time of a mouse click, i.e. the time elapsed between the mouse button being pressed ([Down](E_Ranorex_Mouse_Down.md) event) and released again ([Up](E_Ranorex_Mouse_Up.md) event). |
| | [DefaultMoveTime](P_Ranorex_Mouse_DefaultMoveTime.md) | Gets or sets the default time it takes to move the mouse to a specified position. |
| | [DisableManualInputDuringActions](P_Ranorex_Mouse_DisableManualInputDuringActions.md) | Disables or enables manual mouse input by the user while input actions are performed. |
| | [Enabled](P_Ranorex_Mouse_Enabled.md) | Gets or sets a value indicating whether physical mouse actions are enabled. |
| | [MouseInterpolation](P_Ranorex_Mouse_MouseInterpolation.md) | Gets or sets the current mouse interpolation function. |
| | [Position](P_Ranorex_Mouse_Position.md) | Gets or sets the current position of the mouse in screen coordinates (pixels). |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [ButtonDown](M_Ranorex_Mouse_ButtonDown.md) | Presses the specified mouse button. |
| | [ButtonUp](M_Ranorex_Mouse_ButtonUp.md) | Releases the specified mouse button. |
| | [Click ](M_Ranorex_Mouse_Click.md) | Clicks the left mouse button. |
| | [Click(Point)](M_Ranorex_Mouse_Click_15.md) | Clicks at point with the left mouse button. |
| | [Click(MouseButtons)](M_Ranorex_Mouse_Click_27.md) | Clicks the specified mouse buttons. |
| | [Click(Element)](M_Ranorex_Mouse_Click_1.md) | Clicks on the element with the left mouse button. |
| | [Click(Point, Duration)](M_Ranorex_Mouse_Click_16.md) | Clicks at point with the left mouse button. |
| | [Click(Point, MouseButtons)](M_Ranorex_Mouse_Click_18.md) | Clicks at point with the specified mouse buttons. |
| | [Click(Int32, Int32)](M_Ranorex_Mouse_Click_21.md) | Clicks at point with the left mouse button. |
| | [Click(MouseButtons, Duration)](M_Ranorex_Mouse_Click_28.md) | Clicks the specified mouse buttons. |
| | [Click(Element, Duration)](M_Ranorex_Mouse_Click_2.md) | Clicks on the element with the left mouse button. |
| | [Click(Element, Location)](M_Ranorex_Mouse_Click_3.md) | Clicks on the element with the left mouse button at a specific location location . |
| | [Click(Element, MouseButtons)](M_Ranorex_Mouse_Click_7.md) | Clicks on the element with the specified mouse buttons. |
| | [Click(Point, Int32, Duration)](M_Ranorex_Mouse_Click_17.md) | Clicks at point with the left mouse button the specified number of times . |
| | [Click(Point, MouseButtons, Duration)](M_Ranorex_Mouse_Click_19.md) | Clicks at point with the specified mouse buttons. |
| | [Click(Int32, Int32, Duration)](M_Ranorex_Mouse_Click_22.md) | Clicks at point with the left mouse button. |
| | [Click(Int32, Int32, MouseButtons)](M_Ranorex_Mouse_Click_24.md) | Clicks at point with the specified mouse buttons. |
| | [Click(MouseButtons, Int32, Duration)](M_Ranorex_Mouse_Click_29.md) | Clicks the specified mouse buttons the specified number of times . |
| | [Click(Element, Location, Duration)](M_Ranorex_Mouse_Click_4.md) | Clicks on the element at a specific location. |
| | [Click(Element, Int32, Duration)](M_Ranorex_Mouse_Click_6.md) | Clicks on the element with the left mouse button the specified number of times . |
| | [Click(Element, MouseButtons, Duration)](M_Ranorex_Mouse_Click_8.md) | Clicks on the element with the specified mouse buttons. |
| | [Click(Element, MouseButtons, Location)](M_Ranorex_Mouse_Click_9.md) | Clicks on the element with the specified mouse buttons at a specific location location . |
| | [Click(Element, MouseButtons, Int32)](M_Ranorex_Mouse_Click_13.md) | Clicks on the element with the specified mouse buttons the specified number of times . |
| | [Click(Point, MouseButtons, Int32, Duration)](M_Ranorex_Mouse_Click_20.md) | Clicks at point with the specified mouse buttons the specified number of times . |
| | [Click(Int32, Int32, Int32, Duration)](M_Ranorex_Mouse_Click_23.md) | Clicks at point with the left mouse button the specified number of times . |
| | [Click(Int32, Int32, MouseButtons, Duration)](M_Ranorex_Mouse_Click_25.md) | Clicks at point with the specified mouse buttons. |
| | [Click(Element, Location, Int32, Duration)](M_Ranorex_Mouse_Click_5.md) | Clicks on the element at a specific location, with the left mouse button, the specified number of times . |
| | [Click(Element, MouseButtons, Location, Duration)](M_Ranorex_Mouse_Click_10.md) | Clicks on the element with the specified mouse buttons at a given location. |
| | [Click(Element, MouseButtons, Location, Int32)](M_Ranorex_Mouse_Click_11.md) | Clicks on the element with the specified mouse buttons at a given location the specified number of times . |
| | [Click(Element, MouseButtons, Int32, Duration)](M_Ranorex_Mouse_Click_14.md) | Clicks on the element with the specified mouse buttons the specified number of times . |
| | [Click(Int32, Int32, MouseButtons, Int32, Duration)](M_Ranorex_Mouse_Click_26.md) | Clicks at point with the specified mouse buttons the specified number of times . |
| | [Click(Element, MouseButtons, Location, Int32, Duration)](M_Ranorex_Mouse_Click_12.md) | Clicks at the specified location relative to the element with the specified mouse buttons the specified number of times . |
| | [DoubleClick ](M_Ranorex_Mouse_DoubleClick.md) | DoubleClicks the left mouse button. |
| | [DoubleClick(Point)](M_Ranorex_Mouse_DoubleClick_9.md) | DoubleClicks at point with the left mouse button. |
| | [DoubleClick(MouseButtons)](M_Ranorex_Mouse_DoubleClick_13.md) | DoubleClicks the specified mouse buttons. |
| | [DoubleClick(Element)](M_Ranorex_Mouse_DoubleClick_1.md) | DoubleClicks on the element with the left mouse button. |
| | [DoubleClick(Point, Duration)](M_Ranorex_Mouse_DoubleClick_10.md) | DoubleClicks at point with the left mouse button. |
| | [DoubleClick(Point, MouseButtons)](M_Ranorex_Mouse_DoubleClick_11.md) | DoubleClicks at point with the specified mouse buttons. |
| | [DoubleClick(MouseButtons, Duration)](M_Ranorex_Mouse_DoubleClick_14.md) | DoubleClicks the specified mouse buttons. |
| | [DoubleClick(Element, Duration)](M_Ranorex_Mouse_DoubleClick_2.md) | DoubleClicks on the element with the left mouse button. |
| | [DoubleClick(Element, Location)](M_Ranorex_Mouse_DoubleClick_3.md) | DoubleClicks on the element with the left mouse button at a specific location location . |
| | [DoubleClick(Element, MouseButtons)](M_Ranorex_Mouse_DoubleClick_5.md) | DoubleClicks on the element with the specified mouse buttons. |
| | [DoubleClick(Point, MouseButtons, Duration)](M_Ranorex_Mouse_DoubleClick_12.md) | DoubleClicks at point with the specified mouse buttons. |
| | [DoubleClick(Element, Location, Duration)](M_Ranorex_Mouse_DoubleClick_4.md) | DoubleClicks on the element at a specific location. |
| | [DoubleClick(Element, MouseButtons, Duration)](M_Ranorex_Mouse_DoubleClick_6.md) | DoubleClicks on the element with the specified mouse buttons. |
| | [DoubleClick(Element, MouseButtons, Location)](M_Ranorex_Mouse_DoubleClick_7.md) | DoubleClicks on the element with the specified mouse buttons at a specific location location . |
| | [DoubleClick(Element, MouseButtons, Location, Duration)](M_Ranorex_Mouse_DoubleClick_8.md) | DoubleClicks on the element with the specified mouse buttons at a given location. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetCursorImage ](M_Ranorex_Mouse_GetCursorImage.md) | Returns an image of the current mouse [Cursor](P_Ranorex_Mouse_Cursor.md). |
| | [GetCursorImage(Cursor)](M_Ranorex_Mouse_GetCursorImage_1.md) | Returns an image of the cursor . |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MoveTo(Point)](M_Ranorex_Mouse_MoveTo_4.md) | Moves the mouse to the specified point. |
| | [MoveTo(Element)](M_Ranorex_Mouse_MoveTo.md) | Moves the mouse to the specified element. |
| | [MoveTo(Point, Duration)](M_Ranorex_Mouse_MoveTo_5.md) | Moves the mouse to the specified point. |
| | [MoveTo(Point, Double)](M_Ranorex_Mouse_MoveTo_6.md) | Moves the mouse to the specified point. |
| | [MoveTo(Int32, Int32)](M_Ranorex_Mouse_MoveTo_7.md) | Moves the mouse to the specified point. |
| | [MoveTo(Element, Duration)](M_Ranorex_Mouse_MoveTo_1.md) | Moves the mouse to the specified element. |
| | [MoveTo(Element, Location)](M_Ranorex_Mouse_MoveTo_2.md) | Moves the mouse to the specified location in the element. |
| | [MoveTo(Int32, Int32, Duration)](M_Ranorex_Mouse_MoveTo_8.md) | Moves the mouse to the specified point. |
| | [MoveTo(Int32, Int32, Double)](M_Ranorex_Mouse_MoveTo_9.md) | Moves the mouse to the specified point. |
| | [MoveTo(Element, Location, Duration)](M_Ranorex_Mouse_MoveTo_3.md) | Moves the mouse to the specified location in the element. |
| | [ScrollHorizontalWheel(Double)](M_Ranorex_Mouse_ScrollHorizontalWheel.md) | Scrolls the horizontal mouse wheel. |
| | [ScrollHorizontalWheel(Int32)](M_Ranorex_Mouse_ScrollHorizontalWheel_1.md) | Scrolls the horizontal mouse wheel. |
| | [ScrollWheel(Double)](M_Ranorex_Mouse_ScrollWheel.md) | Scrolls the mouse wheel. |
| | [ScrollWheel(Int32)](M_Ranorex_Mouse_ScrollWheel_1.md) | Scrolls the mouse wheel. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top Events 
| | Name | Description |
|---|---|---|
| | [Down](E_Ranorex_Mouse_Down.md) | Occurs when a mouse button is pressed. |
| | [HorizontalWheel](E_Ranorex_Mouse_HorizontalWheel.md) | Occurs when the horizontal mouse wheel is scrolled. |
| | [Move](E_Ranorex_Mouse_Move.md) | Occurs when the mouse is moved. |
| | [Up](E_Ranorex_Mouse_Up.md) | Occurs when a mouse button is released. |
| | [Wheel](E_Ranorex_Mouse_Wheel.md) | Occurs when the mouse wheel is scrolled. |

 Top See Also 
#### Reference
 Ranorex Namespace