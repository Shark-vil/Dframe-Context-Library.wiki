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

[Source](https://github.com/Shark-vil/Dframe-Context-Library/blob/master/lua/autorun/client/dfcl_dframe_context.lua)

[Example](https://github.com/Shark-vil/Dframe-Context-Library/blob/master/lua/autorun/client/dfcl_demo2.lua)