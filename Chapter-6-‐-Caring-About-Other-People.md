In the previous chapters, we took some shortcuts in how we built our GUI to make things easier to explain. This chapter will clean them up, moving our little interface to be closer to production-ready.

The biggest problem the current project has is that it builds the interface `on_player_created`. This seems fine at first glance, since this way, every new player will get our interface and the `storage` variables that go along with it. This neglects an important nuance though: What happens if the mod is added to a save half-way through? Existing players won't have our GUI since the `on_player_created` event has already happened for them by that point, since they are already part of the save before our mod is first added. We want every player to see our interface of course, so we'll need to address that situation.

The common solution for this is to, in addition to adding the interface for new players, add it for any already existing ones the moment the mod is added. The event to do this is [on_init](https://lua-api.factorio.com/latest/classes/LuaBootstrap.html#on_init), since it only runs the first time our mod runs in a certain save. In it, we'll run through all the existing players and set them up with a `storage` table and an interface.

Before we can do that though, we'll need to reorganize our code a bit. For one, we'll split the code that builds our GUI into its own local function, called `build_interface()`:

```lua
local function build_interface(player)
    local player_storage = storage.players[player.index]

    local screen_element = player.gui.screen
    local main_frame = screen_element.add{type="frame", name="ugg_main_frame", caption={"ugg.hello_world"}}
    main_frame.style.size = {385, 165}
    main_frame.auto_center = true

    local content_frame = main_frame.add{type="frame", name="content_frame", direction="vertical", style="ugg_content_frame"}
    local controls_flow = content_frame.add{type="flow", name="controls_flow", direction="horizontal", style="ugg_controls_flow"}

    local button_caption = (player_storage.controls_active) and {"ugg.deactivate"} or {"ugg.activate"}
    controls_flow.add{type="button", name="ugg_controls_toggle", caption=button_caption}

    local initial_button_count = player_storage.button_count
    controls_flow.add{type="slider", name="ugg_controls_slider", value=initial_button_count, minimum_value=0, maximum_value=#item_sprites, style="notched_slider", enabled=player_storage.controls_active}
    controls_flow.add{type="textfield", name="ugg_controls_textfield", text=tostring(initial_button_count), numeric=true, allow_decimal=false, allow_negative=false, style="ugg_controls_textfield", enabled=player_storage.controls_active}

    local button_frame = content_frame.add{type="frame", name="button_frame", direction="horizontal", style="ugg_deep_frame"}
    button_frame.add{type="table", name="button_table", column_count=#item_sprites, style="filter_slot_table"}
    build_sprite_buttons(player)
end
```

At the same time we move this code over, we fixed something that's bad form when building interfaces. You might have noticed that we always build our first button with the `caption` set to `"{ugg.deactivate}"`. This worked out since we also defined the player's `storage` value `controls_active` to start off as `true`. The problem created by this though is that should we decide to change the initial value of `controls_active` at some point, we need to remember to also change the button's `caption` at the same time. This is bad for maintainability as it is a likely source of bugs. It's smarter to just avoid this being a problem in the first place by taking a look at the value in `storage` and decide the `caption` from there.

We apply the same logic to our slider and textfield, both of which always started out at `0` previously: They now incorporate the `button_count` variable we define in `storage`. Third third and last piece of the interface `build_sprite_buttons()` is actually already resistant to us changing the initial value of `selected_item` since it looked at `storage` when building itself from the start.

While we're moving things around, we'll do the same thing for the code that actually initializes `storage` for a given player, since that, too, needs to be done for every player that's already present in a save:

```lua
local function initialize_storage(player)
    storage.players[player.index] = { controls_active = true, button_count = 0, selected_item = nil }
end
```

With these two functions in place, we can adjust both our `on_player_created` and our `on_init` handlers. They are now pretty simple as they just need to call the existing functionality, starting with the new code for `on_player_created`:

```lua
script.on_event(defines.events.on_player_created, function(event)
    local player = game.get_player(event.player_index)
    initialize_storage(player)
    build_interface(player)
end)
```

The order of these two function calls matter, now that the code looks at `storage` for how to configure the initial interface: The player's `storage` needs to be filled in before `build_interface()` can use it.

Then, we do much the same `on_init`, except that we build our GUI for every player that's already present, which can find by looping through `game.players`. We still initialize the `storage.players` table, same as before:

```lua
script.on_init(function()
    [ ... ]

    storage.players = {}

    for _, player in pairs(game.players) do
        initialize_storage(player)
        build_interface(player)
    end
end)
```

Note that the local functions `build_interface()` and `initialize_storage()` need to be defined before any event handlers that call them in our `control.lua` file due to how locals work in Lua. In the same vein, `build_sprite_buttons()` needs to be defined before `build_interface()` is. In general, your file should be structured to first define all local functions in the appropriate order, then define the event handlers that rely upon these local functions. If your project gets bigger, you'll want to think about splitting your functionality into several files, but that's not something this tutorial will go into.

One last thing that should be brought up is the case of a player leaving the game permanently. This is pretty rare, but we should still clean up after them. Currently, when a player leaves, their entry in the `storage` table would be left behind, polluting it unnecessarily. To prevent this, we need to listen to the [on_player_removed](https://lua-api.factorio.com/latest/events.html#on_player_removed) event and just get rid of their entry by setting it to `nil`:

```lua
script.on_event(defines.events.on_player_removed, function(event)
    storage.players[event.player_index] = nil
end)
```

With these issues taken care of, our mod now works properly in multiplayer and is less fragile, should we want to change the initial state of the interface. The next chapter can focus on another important part of GUI design: Binding our interface to a keyboard shortcut the player can use, and making its behavior fit in better with base game interfaces.

*You can download a snapshot of the mod at this point [here](https://github.com/ClaudeMetz/UntitledGuiGuide/raw/master/code/chapter-6/UntitledGuiGuide_1.1.6.zip).*
