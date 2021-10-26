## Methods
```lua
--[[
    Description:
    Creates a class object.
--]]
DFCL:New( ui_name )
```

```lua
--[[
    Description:
    Returns the main panel.
    --------------
    @return (Panel) - Main Panel
--]]
public:GetMainPanel()
```

```lua
--[[
    Description:
    Sets whether to update the state through the main method or not.
    --------------
    @param (Boolean) status - Turns on the MakePopup if true
--]]
public:EnableMakePopup( status )
```

```lua
--[[
    Description:
    Returns the state of keystrokes (abbreviated method).
    --------------
    @param (Boolean) status - Will return the true if there is focus
--]]
public:GetKeyboardState( panel )
```

```lua
--[[
    Description:
    Returns the state of mouse clicks (shortened method).
    --------------
    @param (Boolean) status - Will return the true if there is focus
--]]
public:GetMouseState( panel )
```

```lua
--[[
    Description:
    Focuses the main panel and all the dependencies.
--]]
public:MakePopup()
```

```lua
--[[
    Description:
    Registers the panel in the system.
    --------------
    @param (Panel) panel - Panel for registration in the system
    @param (Boolean : false) isMainPanel - Is this the main panel or not
--]]
public:AddPanel( panel, isMainPanel )
```

```lua
--[[
    Description:
    Removes a panel from the system.
    --------------
    @param (Panel) panel - Panel object to delete
--]]
public:RemovePanel( panel )
```

```lua
--[[
    Description:
    Adds focus tracking for a panel group with the specified name.
    If the context menu closes, the focus will return, provided that it was previously.
    --------------
    @param (String) panelName - Panel name (Example: "DTextEntry")
--]]
public:AddFocusName( panelName )
```

```lua
--[[
    Description:
    Deletes focus tracking for a panel group.
    --------------
    @param (String) panelName - Panel name (Example: "DTextEntry")
--]]
public:RemoveFocusName( panelName )
```

```lua
--[[
    Description:
    Adds focus tracking for a panel. If the context menu closes,
        the focus will return, provided that it was previously.
    --------------
    @param (Panel) panel - A panel object
--]]
public:AddFocusPanel( panel )
```

```lua
--[[
    Description:
    Deletes focus tracking for a panel.
    --------------
    @param (Panel) panel - A panel object
--]]
public:RemoveFocusPanel( panel )
```

```lua
--[[
    Description:
    Forcibly trying to set focus on the panel.
    --------------
    @param (Panel) panel - A panel object
--]]
public:SetFocusPanel( panel )
```

```lua
--[[
    Description:
    Adds a panel to the ignore list.
    --------------
    @param (Panel) panel - A panel object
--]]
public:AddIgnorePanel( panel )
```

```lua
--[[
    Description:
    Check that the panel is in the ignored list.
    --------------
    @return (Boolean) - Returns true if the panel is in the ignored list
--]]
public:IsIgnorePanel( panel )
```

```lua
--[[
    Description:
    Get a list of ignored objects.
    --------------
    @return (Panel[]) - List of ignore panel objects
--]]
public:GetIgnorePanels()
```

```lua
--[[
    Description:
    Removes a panel from the ignored list.
    --------------
    @param (Panel) panel - A panel object
--]]
public:RemoveIgnorePanel( panel )
```

```lua
--[[
    Description:
    Returns the name for the hooks.
    --------------
    @return (String) - Name of hooks
--]]
public:GetEventName()
```

```lua
--[[
    Description:
    Returns a list of registered panels.
    --------------
    @return (Panel[]) - List of panel objects
--]]
public:GetPanels()
```

```lua
--[[
    Description:
    Sets the state of the panel.
    --------------
    @param (Panel) panel - A panel object
    @param (Boolean) keyboard_state - Keyboard activity status
    @param (Boolean) mouse_state - Mouse activity status
--]]
public:PanelState( panel, keyboard_state, mouse_state )
```

```lua
--[[
    Description:
    Sets the state for the selected panel list.
    --------------
    @param (Panel[]) panels - List of panel objects
    @param (Boolean) keyboard_state - Keyboard activity status
    @param (Boolean) mouse_state - Mouse activity status
--]]
public:PanelsState( panels, keyboard_state, mouse_state )
```

```lua
--[[
    Description:
    Sets the state for all panels.
    --------------
    @param (Boolean) keyboard_state - Keyboard activity status
    @param (Boolean) mouse_state - Mouse activity status
--]]
public:PanelAllState( keyboard_state, mouse_state )
```

```lua
--[[
    Description:
    Resets the state of panels.
--]]
public:PanelStateReset()
```

```lua
--[[
    Description:
    Returns the status of the context menu.
    --------------
    @return (Boolean) - Will return true if the context menu is open
--]]
public:ContextMenuIsOpen()
```

```lua
--[[
    Description:
    Destroys an object of a class and its dependencies.
--]]
public:Destruct()
```

```lua
--[[
    Description:
    Calls the destruction method if the menu does not exist.
    --------------
    @return (Boolean) - Will return the true in case of destruction
--]]
public:DestructInvalidMenu()
```

```lua
--[[
    Description:
    Adds a mouse click listener to control the state of panels.
--]]
public:AddMouseClickListener()
```

```lua
--[[
    Description:
    Removes a mouse click listener.
--]]
public:RemoveMouseClickListener()
```

```lua
--[[
    Description:
    Adds a context menu listener to control the state of panels.
--]]
public:AddContextMenuListener()
```

```lua
--[[
    Description:
    Deletes the context menu listener.
--]]
public:RemoveContextMenuListener()
```

[Source](https://github.com/Shark-vil/Dframe-Context-Library/blob/master/lua/autorun/client/dfcl_library.lua)

[Example](https://github.com/Shark-vil/Dframe-Context-Library/blob/master/lua/autorun/client/dfcl_demo.lua)