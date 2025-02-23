`mod-gui` is a little system the developers built into the game to try and give modders a unified way to present some buttons and small windows to the user. It's existed for quite a while, but never got official documentation besides the comments in its Lua source file (found in `Factorio/data/core/lualib/mod-gui.lua`). It has mostly been replaced by the [shortcut bar](https://wiki.factorio.com/Shortcut_bar) and the ability to place frames anywhere using [LuaGui.screen](https://lua-api.factorio.com/latest/classes/LuaGui.html#screen), but as it's still widely used, it makes sense to document it nonetheless.

## `mod-gui` Buttons

Starting with the button part, which will look something like this in-game:

![Screenshot highlighting the button flow](https://github.com/ClaudeMetz/UntitledGuiGuide/blob/master/images/mod_gui_button_flow.png?raw=true)

This collection of buttons on the top left of the screen can be added to by any mod that wants to do so. Before this existed, mods added buttons of varying styles and sizes to the top left, which was quite messy. This library's goal is to unify the location and style used so it all blends together nicely. Do note that this is a legacy system. You should consider using a [shortcut](https://lua-api.factorio.com/latest/prototypes/ShortcutPrototype.html) instead for any new mod.

Adding the button itself is pretty straightforward, there's just two aspects that need to be correct: The parent and the style of your button. A typical creation looks something like this:

```lua
mod_gui = require("mod-gui")

script.on_event(defines.events.on_player_created, function(event)
    local player = game.get_player(event.player_index)
    local button_flow = mod_gui.get_button_flow(player)
    button_flow.add{type="sprite-button", name="ugg_refresh", sprite="utility/refresh", style=mod_gui.button_style}
end)
```

First, make sure that you correctly require the `mod-gui` module. Since its part of the vanilla game, you can require it by name without any other specifications. Then, when you want to create the button (`on_player_created` in this case), you need to make sure to add your button to the flow that `mod_gui.get_button_flow()` returns. The details of the button are pretty much entirely up to you, as long as you use the `mod_gui.button_style` style for it. You can use any `sprite`, `tooltip`, `mouse_button_filter`, `name` or `tags` that you want. You can even make it a simple `button` as long as your caption is only a couple of letters long.

## `mod-gui` Frames

The `mod-gui` library has a separate secondary purpose, namely providing a shared space into which mods can put entire frames. It'll look something like this:

![Screenshot highlighting the frame flow](https://github.com/ClaudeMetz/UntitledGuiGuide/blob/master/images/mod_gui_frame_flow.png?raw=true)

This is a collection of frames that'll stack along the left side of the screen. Its purpose is similar to that of the `button_flow`, just for frames. Do note that this is also a legacy system, and should really be avoided. The better approach is to use [LuaGui.screen](https://lua-api.factorio.com/latest/classes/LuaGui.html#screen) which both allows you to place your frame anywhere you want and also allows users to move it around if they need to.

The implementation is very similar to the one for the `mod-gui` buttons:

```lua
mod_gui = require("mod-gui")

script.on_event(defines.events.on_player_created, function(event)
    local player = game.get_player(event.player_index)
    local button_flow = mod_gui.get_frame_flow(player)
    button_flow.add{type="frame", caption="Problems with Factorio", style=mod_gui.frame_style}
end)
```

Same proceedure as before, require `mod-gui`, build the frame in the event of your choice while making sure to add it to the flow returned by `mod_gui.get_frame_flow()`. Here again, define your frame in any way you like as long as you use the `mod_gui.frame_style` style. It's advisable to try and limit the width of your frame so it doesn't protrude into the player's view too much.
