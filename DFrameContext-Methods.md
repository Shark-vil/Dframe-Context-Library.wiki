```lua
--[[
    Description:
    Activates the synchronization of the panel manager and the children of the main panel
    --------------
    @param (Float : 1) sync_time - Sync refresh rate in seconds
--]]
PANEL:ChildSync( sync_time )
```

```lua
--[[
    Description:
    Returns the panel manager
    --------------
    @return (Metatable) - Meta table panel manager
--]]
PANEL:GetPanelManager()
```

```lua
--[[
    Description:
    Destroys the panel manager and all its dependencies
--]]
PANEL:Destruct()
```

```lua
--[[
    Description:
    Adds focus tracking for a panel group with the specified name.
    If the context menu closes, the focus will return, provided that it was previously.
    --------------
    @param (String) panelName - Panel name (Example: "DTextEntry")
--]]
PANEL:AddFocusName( panelName )
```

```lua
--[[
    Description:
    Deletes focus tracking for a panel group.
    --------------
    @param (String) panelName - Panel name (Example: "DTextEntry")
--]]
PANEL:RemoveFocusName( panelName )
```

```lua
--[[
    Description:
    Adds focus tracking for a panel. If the context menu closes,
        the focus will return, provided that it was previously.
    --------------
    @param (Panel) panel - A panel object
--]]
PANEL:AddFocusPanel( panel )
```

```lua
--[[
    Description:
    Deletes focus tracking for a panel.
    --------------
    @param (Panel) panel - A panel object
--]]
PANEL:RemoveFocusPanel( panel )
```

[Source](https://github.com/Shark-vil/Dframe-Context-Library/blob/master/lua/autorun/client/dfcl_dframe_context.lua)

[Example](https://github.com/Shark-vil/Dframe-Context-Library/blob/master/lua/autorun/client/dfcl_demo2.lua)