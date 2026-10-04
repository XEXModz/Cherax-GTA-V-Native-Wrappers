# Cherax GTA V Native Wrappers

A Lua convenience layer for Cherax script developers. It exposes GTA V natives as named functions grouped by native namespace, so scripts can call functions such as `PLAYER.PLAYER_ID()` instead of invoking native hashes manually.

This is a wrapper for GTA V natives used from Cherax Lua. It is not a standalone Lua library and requires Cherax's `Natives.Invoke*` API.

## Install

Place `natives.lua` in a folder that Cherax Lua can load modules from. For example:

```text
<Cherax menu folder>\Lua\JewScript\natives.lua
```

Add that folder to `package.path`, then require the module:

```lua
local luaRoot = FileMgr.GetMenuRootPath() .. "\\Lua\\"
package.path = luaRoot .. "JewScript\\?.lua;" .. package.path
require("natives")
```

The module defines globals such as `PLAYER`, `AUDIO`, and `SYSTEM`.

## Example

```lua
local neverWanted = FeatureMgr.AddFeature(
    Utils.joaat("LUA_NeverWanted"), "Never Wanted", eFeatureType.Toggle, "",
    function(f)
        if not f:IsToggled() then return end
        local playerId = PLAYER.PLAYER_ID()
        if PLAYER.IS_PLAYER_PLAYING(playerId) and PLAYER.GET_PLAYER_WANTED_LEVEL(playerId) > 0 then
            PLAYER.SET_PLAYER_WANTED_LEVEL(playerId, 0, false)
            PLAYER.SET_PLAYER_WANTED_LEVEL_NOW(playerId, false)
        end
    end
)
```
