The loader `EEex.exe` will inject the `EEex.dll` into the EE game. 

The `EEex.dll` searches the EE game for known EE game functions and EE game global variables by matching byte patterns defined in the `EEex.db` pattern database. `EEex.dll` also looks for a specific address to patch a redirection to a `EEexLuaInit` function located within itself.

The `EEexLuaInit` function, when called by the EE game engine, registers the lua `EEex_Init` function with the lua state and sets it to globally visible.

The lua `EEexInit` function in turn registers and sets global visibility to other lua functions defined in `EEex.dll`. These lua functions are then available for usage from within EEex lua files and game script files.