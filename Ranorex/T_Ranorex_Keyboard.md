# Keyboard Class

> **Summary:** Provides keyboard actions and events.


| | Keyboard Class |
|---|---|

 
> **Summary:** Provides keyboard actions and events.
 Inheritance Hierarchy System Object 
 Ranorex Keyboard 
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class KeyboardPublic Class Keyboard
```

 
The Keyboard type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [Keyboard](M_Ranorex_Keyboard__ctor.md) | Initializes a new instance of the Keyboard class |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [AbortKey](P_Ranorex_Keyboard_AbortKey.md) | Gets or sets a key-modifier combination that aborts the current thread if pressed. |
| | [CharacterMappingEnabled](P_Ranorex_Keyboard_CharacterMappingEnabled.md) | Gets or sets a value whether Unicode characters are tried to be mapped to virtual keyboard inputs. |
| | [DefaultKeyPressTime](P_Ranorex_Keyboard_DefaultKeyPressTime.md) | Gets or sets the default time for a key press, i.e. the time elapsed between a key being pressed ([KeyDown](E_Ranorex_Keyboard_KeyDown.md) event) and released ([KeyUp](E_Ranorex_Keyboard_KeyUp.md) event) again. |
| | [Enabled](P_Ranorex_Keyboard_Enabled.md) | Gets or sets a value indicating whether physical keyboard actions are enabled. |
| | [PauseKey](P_Ranorex_Keyboard_PauseKey.md) | Gets or sets a key-modifier combination that pauses or resumes the current test execution if pressed. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Down(Char)](M_Ranorex_Keyboard_Down.md) | Sets the state of the key associated with the specified character to pressed/down. |
| | [Down(Keys)](M_Ranorex_Keyboard_Down_2.md) | Sets the state of the specified key to pressed/down. |
| | [Down(Char, Boolean)](M_Ranorex_Keyboard_Down_1.md) | Sets the state of the key associated with the specified character to pressed/down. |
| | [Down(Keys, Int32, Boolean)](M_Ranorex_Keyboard_Down_3.md) | Sets the state of the specified key to pressed/down. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [EscapeSequence](M_Ranorex_Keyboard_EscapeSequence.md) | Replaces escape characters in sequence by their escaped representation to be used with the [Press(String)](M_Ranorex_Keyboard_Press_8.md) method. |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetSequenceFromKeyEvents(IList KeyValuePair KeyEventArgs, Boolean )](M_Ranorex_Keyboard_GetSequenceFromKeyEvents.md) | Gets a string that can be passed to [Press(String)](M_Ranorex_Keyboard_Press_8.md) from a list of key events. |
| | [GetSequenceFromKeyEvents(IList KeyValuePair KeyEventArgs, Boolean , Int32)](M_Ranorex_Keyboard_GetSequenceFromKeyEvents_1.md) | Gets a string that can be passed to [Press(String)](M_Ranorex_Keyboard_Press_8.md) from a list of key events. |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [PrepareFocus](M_Ranorex_Keyboard_PrepareFocus.md) | Tries to set the focus to the specified element if necessary and also tries to make the element visible (if EnsureVisible is specified). |
| | [Press(Char)](M_Ranorex_Keyboard_Press_2.md) | Presses the key associated with the specified character and releases it again. |
| | [Press(String)](M_Ranorex_Keyboard_Press_8.md) | Presses the keys specified by sequence . |
| | [Press(Keys)](M_Ranorex_Keyboard_Press_10.md) | Presses the specified key and releases it again. |
| | [Press(Char, Duration)](M_Ranorex_Keyboard_Press_3.md) | Presses the key associated with the specified character and releases it again after the specified time. |
| | [Press(Char, Boolean)](M_Ranorex_Keyboard_Press_7.md) | Presses the key associated with the specified character and releases it again. |
| | [Press(String, Duration)](M_Ranorex_Keyboard_Press_9.md) | Presses the keys specified by sequence . |
| | [Press(Keys, Duration)](M_Ranorex_Keyboard_Press_11.md) | Presses the specified key and releases it again after the specified time. |
| | [Press(Element, String)](M_Ranorex_Keyboard_Press.md) | Presses the keys specified by sequence . |
| | [Press(Char, Duration, Boolean)](M_Ranorex_Keyboard_Press_4.md) | Presses the key associated with the specified character and releases it again after the specified time. |
| | [Press(Char, Duration, Int32)](M_Ranorex_Keyboard_Press_5.md) | Presses and releases the key associated with the specified character for the specified number of times. |
| | [Press(Keys, Duration, Int32)](M_Ranorex_Keyboard_Press_12.md) | Presses and releases the specified key for the specified number of times. |
| | [Press(Element, String, Duration)](M_Ranorex_Keyboard_Press_1.md) | Presses the keys specified by sequence . |
| | [Press(Char, Duration, Int32, Boolean)](M_Ranorex_Keyboard_Press_6.md) | Presses and releases the key associated with the specified character for the specified number of times. |
| | [Press(Keys, Int32, Duration, Int32, Boolean)](M_Ranorex_Keyboard_Press_13.md) | Presses and releases the specified key for the specified number of times. |
| | [Set(Char, Boolean)](M_Ranorex_Keyboard_Set.md) | Sets the state of the key associated with the specified character to either pressed/down or released/up. |
| | [Set(Keys, Boolean)](M_Ranorex_Keyboard_Set_2.md) | Sets the state of the specified key to either pressed/down or released/up. |
| | [Set(Char, Boolean, Boolean)](M_Ranorex_Keyboard_Set_1.md) | Sets the state of the key associated with the specified character to either pressed/down or released/up. |
| | [Set(Keys, Int32, Boolean, Boolean)](M_Ranorex_Keyboard_Set_3.md) | Sets the state of the specified key to either pressed/down or released/up. |
| | [ToKey](M_Ranorex_Keyboard_ToKey.md) | Converts the specified string representation (see [ToString(Keys)](M_Ranorex_Keyboard_ToString.md)) to a [Keys](https://docs.microsoft.com/dotnet/api/system.windows.forms.keys) value. |
| | [ToString ](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString(Keys)](M_Ranorex_Keyboard_ToString.md) | Returns a string representation of the specified key. |
| | [Up(Char)](M_Ranorex_Keyboard_Up.md) | Sets the state of the key associated with the specified character to released/up. |
| | [Up(Keys)](M_Ranorex_Keyboard_Up_2.md) | Sets the state of the specified key to released/up. |
| | [Up(Char, Boolean)](M_Ranorex_Keyboard_Up_1.md) | Sets the state of the key associated with the specified character to released/up. |
| | [Up(Keys, Int32, Boolean)](M_Ranorex_Keyboard_Up_3.md) | Sets the state of the specified key to released/up. |

 Top Events 
| | Name | Description |
|---|---|---|
| | [KeyDown](E_Ranorex_Keyboard_KeyDown.md) | Occurs when a key is pressed or hold down. |
| | [KeyUp](E_Ranorex_Keyboard_KeyUp.md) | Occurs when a key is released. |

 Top Fields 
| | Name | Description |
|---|---|---|
| | [DefaultScanCode](F_Ranorex_Keyboard_DefaultScanCode.md) | Specify this value if you want to use the default hardware scan code corresponding to a specified virtual key code (see [Keys](https://docs.microsoft.com/dotnet/api/system.windows.forms.keys)). |

 Top See Also 
#### Reference
 Ranorex Namespace