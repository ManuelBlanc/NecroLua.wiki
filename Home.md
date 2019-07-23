# NecroLua
Welcome to the NecroLua wiki! This is still a work-in-progress.

## API reference
### `necrolua.enumsymbols` and `necrolua.enumtypes`
Enumerate all symbols/types that match a pattern.
```lua
necrolua.enumsymbols(mask, cb)
necrolua.enumtypes(mask, cb)
```
#### Arguments
+ `mask` A wildcard string that is matched against the name. Can contain the `*` wildcard.
+ `cb` A Lua function that receives a table with the symbol/type information
#### Example
```lua
-- List all symbols related to the Player class.
necrolua.enumsymbols("c_Player::*", function(symbol_info)
  print(symbol_info.Name)
end)
```

### `necrolua.hook`
```lua
necrolua.hook(symbol, handler)
```
#### Arguments
+ `symbol` A full symbol.
+ `handler` A Lua function that receives the original function and the original arguments.
#### Example
```lua
-- Invert the "electrified" state.
necrolua.hook("c_Player::p_GetElectricStrength", function(func, self)
  return 1 - func(self)
end)
```
