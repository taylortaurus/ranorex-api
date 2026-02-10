# Role Class

> **Summary:** Roles are predefined capabilities.


| | Role Class |
|---|---|

 
> **Summary:** Roles are predefined capabilities.
 Inheritance Hierarchy System Object 
 Ranorex.Core Descriptor 
 Ranorex.Core Capability 
 Ranorex.Core Role 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[SerializableAttribute]
public sealed class Role : Capability<SerializableAttribute>
Public NotInheritable Class Role
	Inherits Capability
```

 
The Role type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [Actions](P_Ranorex_Core_Capability_Actions.md) | A list of actions, provided as a by-name dictionary. (Inherited from [Capability](T_Ranorex_Core_Capability.md).) |
| | [Attributes](P_Ranorex_Core_Capability_Attributes.md) | A list of attributes, provided as a by-name dictionary. (Inherited from [Capability](T_Ranorex_Core_Capability.md).) |
| | [ContentAttributeName](P_Ranorex_Core_Capability_ContentAttributeName.md) | The name of the attribute for this capability which represents the content of an element. or null if the capability has no content attribute. (Inherited from [Capability](T_Ranorex_Core_Capability.md).) |
| | [Description](P_Ranorex_Core_Descriptor_Description.md) | The description of instance the descriptor refers to. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [DisplayName](P_Ranorex_Core_Descriptor_DisplayName.md) | The name of the instance the descriptor refers to, with arbitrary casing. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Icon](P_Ranorex_Core_Capability_Icon.md) | An icon representing the capability. Should be 16x16 pixels. (Inherited from [Capability](T_Ranorex_Core_Capability.md).) |
| | [IsUsefulContainer](P_Ranorex_Core_Capability_IsUsefulContainer.md) | If true, the capability represents, from a user interface perspective, a useful/logical container. (Inherited from [Capability](T_Ranorex_Core_Capability.md).) |
| | [LabelAttributeName](P_Ranorex_Core_Capability_LabelAttributeName.md) | The name of the attribute for this capability which acts as a label for an element. or null if the capability has no label attribute. (Inherited from [Capability](T_Ranorex_Core_Capability.md).) |
| | [Name](P_Ranorex_Core_Descriptor_Name.md) | The name of the instance the descriptor refers to. This is enforced to be lower-case. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [ShortDisplayName](P_Ranorex_Core_Capability_ShortDisplayName.md) | The shorthand display name of this capability. (Inherited from [Capability](T_Ranorex_Core_Capability.md).) |
| | [ShortName](P_Ranorex_Core_Capability_ShortName.md) | The shorthand name of this capability. (Inherited from [Capability](T_Ranorex_Core_Capability.md).) |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [CompareTo](M_Ranorex_Core_Descriptor_CompareTo.md) | Compares the current descriptor with another descriptor. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Equals(Object)](M_Ranorex_Core_Capability_Equals_1.md) | Determines whether the specified [Object](https://docs.microsoft.com/dotnet/api/system.object) is equal to this instance. (Inherited from [Capability](T_Ranorex_Core_Capability.md).) |
| | [Equals(Capability)](M_Ranorex_Core_Capability_Equals.md) | Indicates whether the current object is equal to another object of the same type. (Inherited from [Capability](T_Ranorex_Core_Capability.md).) |
| | [Equals(Descriptor)](M_Ranorex_Core_Descriptor_Equals.md) | Indicates whether the current object is equal to another object of the same type. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetAllRoles](M_Ranorex_Core_Role_GetAllRoles.md) | Returns a list of all available roles. |
| | [GetHashCode](M_Ranorex_Core_Capability_GetHashCode.md) | Returns a hash code for this instance. (Inherited from [Capability](T_Ranorex_Core_Capability.md).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](M_Ranorex_Core_Capability_ToString.md) | To string. (Inherited from [Capability](T_Ranorex_Core_Capability.md).) |

 Top Fields 
| | Name | Description |
|---|---|---|
| | [Button](F_Ranorex_Core_Role_Button.md) | Represents a push button. |
| | [Cell](F_Ranorex_Core_Role_Cell.md) | Represents a table cell. |
| | [CheckBox](F_Ranorex_Core_Role_CheckBox.md) | Represents a check box that allows the user to select a true or false condition. |
| | [Column](F_Ranorex_Core_Role_Column.md) | Represents a table column. |
| | [ComboBox](F_Ranorex_Core_Role_ComboBox.md) | Represents a combo box control. |
| | [Container](F_Ranorex_Core_Role_Container.md) | Represents a logical container element, such as a panel or groupbox. |
| | [ContextMenu](F_Ranorex_Core_Role_ContextMenu.md) | Represents a context popup menu. |
| | [DateTime](F_Ranorex_Core_Role_DateTime.md) | Represents a datetime picker or calendar control. |
| | [Desktop](F_Ranorex_Core_Role_Desktop.md) | Represents the operating system desktop. |
| | [Form](F_Ranorex_Core_Role_Form.md) | Represents an application main window or a dialog window. |
| | [Grip](F_Ranorex_Core_Role_Grip.md) | Represents an element that can be moved or dragged, e.g. a size grip for resizing windows or controls. |
| | [Host](F_Ranorex_Core_Role_Host.md) | Represents the host machine running Ranorex. |
| | [Indicator](F_Ranorex_Core_Role_Indicator.md) | Represents the indicator part of a slider or scrollbar. |
| | [Link](F_Ranorex_Core_Role_Link.md) | Represents a hyperlink. |
| | [List](F_Ranorex_Core_Role_List.md) | Represents a logical list such as a listbox. |
| | [ListItem](F_Ranorex_Core_Role_ListItem.md) | Represents an item in a list. |
| | [MenuBar](F_Ranorex_Core_Role_MenuBar.md) | Represents a menu bar. |
| | [MenuItem](F_Ranorex_Core_Role_MenuItem.md) | Represents an entry in a menubar or context menu. |
| | [NumberPicker](F_Ranorex_Core_Role_NumberPicker.md) | Represents a progress bar. |
| | [Picture](F_Ranorex_Core_Role_Picture.md) | Represents a picture, icon, image or diagram. |
| | [ProgressBar](F_Ranorex_Core_Role_ProgressBar.md) | Represents a progress bar. |
| | [RadioButton](F_Ranorex_Core_Role_RadioButton.md) | Represents a radio button which enables the user to select a single option from a group of choices. |
| | [Row](F_Ranorex_Core_Role_Row.md) | Represents a table row. |
| | [ScrollBar](F_Ranorex_Core_Role_ScrollBar.md) | Represents a vertical or horizontal scroll bar control. |
| | [Separator](F_Ranorex_Core_Role_Separator.md) | Represents a separator used for menus and toolbars. |
| | [Slider](F_Ranorex_Core_Role_Slider.md) | Represents a slider or trackbar control. |
| | [StatusBar](F_Ranorex_Core_Role_StatusBar.md) | Represents a status bar usually located at the bottom of a form. |
| | [Table](F_Ranorex_Core_Role_Table.md) | Represents a table or grid, consisting of rows and columns. |
| | [TabPage](F_Ranorex_Core_Role_TabPage.md) | Represents a tab page in a tab page list. |
| | [TabPageList](F_Ranorex_Core_Role_TabPageList.md) | Represents a tab page list. |
| | [Text](F_Ranorex_Core_Role_Text.md) | Represents an edit box, a text area, or static text. |
| | [TitleBar](F_Ranorex_Core_Role_TitleBar.md) | Represents the title bar of a form or dialog window. |
| | [ToolBar](F_Ranorex_Core_Role_ToolBar.md) | Represents a tool bar. |
| | [ToolTip](F_Ranorex_Core_Role_ToolTip.md) | Represents tooltip popup. |
| | [Tree](F_Ranorex_Core_Role_Tree.md) | Represents a tree control. |
| | [TreeItem](F_Ranorex_Core_Role_TreeItem.md) | Represents an item in a tree. |
| | [Unknown](F_Ranorex_Core_Role_Unknown.md) | Represents a UI element which cannot be further categorized. |

 Top See Also 
#### Reference
 Ranorex.Core Namespace