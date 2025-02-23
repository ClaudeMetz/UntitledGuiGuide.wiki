One last topic we haven't touched on yet are migrations. With GUIs, as with most other mods, there are some considerations to be made when you release an update for your mod. You need to consider the case where you update how some part of your interface works, and make sure this doesn't cause issues for saves that had a previous version of your mod running.

Taking the tutorial GUI as an example, imagine the following scenario: A player has the interface open and saves the map. Then, they quit and update the mod. With the update you pushed, you removed the activation button because you didn't like it anymore. When the user reloads their previous save, the old GUI will still be open, and it'll still have the button in there. This is because GUIs persist between saves, and are only removed when you explicitly destroy them. Then, when the user presses this leftover button, it will either do nothing, or in some situations, even crash the game because along with the button, you removed all the code handling user actions on it.

This simple situation is just to illustrate the kind of problems that can come up when you make changes, often without you noticing until it's too late and the update is already in users' hands. There is a general solution to this, thankfully. You can detect when your mod has been updated between now and the last time the save was loaded, and just destroy any of your GUIs at that point. This way, when the user brings it up from that point on, it'll run the updated builder function (without the button in our example) and all will be well.

To accomplish this, the game provides the very useful [on_configuration_changed](https://lua-api.factorio.com/latest/classes/LuaBootstrap.html#on_configuration_changed) event. It is fired when a save is loaded up and the game has been updated or any mod has been added, removed or updated. We'll register for it in the following way:

```lua
script.on_configuration_changed(function(config_changed_data)
    if config_changed_data.mod_changes["UntitledGuiGuide"] then
        for _, player in pairs(game.players) do
            local main_frame = player.gui.screen.main_frame
            if main_frame ~= nil then toggle_interface(player) end
        end
    end
end)
```

This code first makes sure that the version of our mod has actually changed using `config_changed_data.mod_changes`, because as mentioned, the event is also fired for a number of other reasons. This step could be skipped though. Then, it goes through every player on this save and removes our GUI from them if they have it open, again reusing the `toggle_interface()` function. And that's it; You won't have to worry about mistakenly keeping around old version of your interface anymore. If you add more root GUI elements to your mod, you'll need to make sure to remove them here as well of course.

Now that we have a way to migrate our GUIs, there's something else about our code that we can simplify, should we want to. Note that the method we'll have a look at now is not necessarily better than what we do currently, but it's an alternative approach you can take if you prefer it.

Up until now, when we needed a reference to one of our GUI elements, we'd traverse the tree starting at `player.gui.screen`. This is a bit clumsy, and pretty fragile to changes in our interface layout. The alternative is to save the elements we want to refer back to in `storage`. This approach requires some more book-keeping, but has some advantages. Let's take a look at how to make this work.

The first step is to give ourselves a place in `storage` where we can neatly store the references to the important elements. In our case, we'll add a table to each player's `storage` and simply call it `elements`. To do so, we need to update the `initialize_storage()` function once again:

```lua
local function initialize_storage(player)
    storage.players[player.index] = { controls_active = true, button_count = 0, selected_item = nil, elements = {} }
end
```

Then, we need to populate that table. We do so the moment we create the elements, which is in `build_interface()`:

```lua
local function build_interface(player)
    local player_storage = storage.players[player.index]

    local screen_element = player.gui.screen
    local main_frame = screen_element.add{type="frame", name="ugg_main_frame", caption={"ugg.hello_world"}}
    main_frame.style.size = {385, 165}
    main_frame.auto_center = true

    player.opened = main_frame
    player_storage.elements.main_frame = main_frame

    local content_frame = main_frame.add{type="frame", name="content_frame", direction="vertical", style="ugg_content_frame"}
    local controls_flow = content_frame.add{type="flow", name="controls_flow", direction="horizontal", style="ugg_controls_flow"}

    local button_caption = (player_storage.controls_active) and {"ugg.deactivate"} or {"ugg.activate"}
    controls_flow.add{type="button", name="ugg_controls_toggle", caption=button_caption}

    local initial_button_count = player_storage.button_count
    local controls_slider = controls_flow.add{type="slider", name="ugg_controls_slider", value=initial_button_count, minimum_value=0, maximum_value=#item_sprites, style="notched_slider", enabled=player_storage.controls_active}
    player_storage.elements.controls_slider = controls_slider
    local controls_textfield = controls_flow.add{type="textfield", name="ugg_controls_textfield", text=tostring(initial_button_count), numeric=true, allow_decimal=false, allow_negative=false, style="ugg_controls_textfield", enabled=player_storage.controls_active}
    player_storage.elements.controls_textfield = controls_textfield

    local button_frame = content_frame.add{type="frame", name="button_frame", direction="horizontal", style="ugg_deep_frame"}
    local button_table = button_frame.add{type="table", name="button_table", column_count=#item_sprites, style="filter_slot_table"}
    player_storage.elements.button = button_table
    build_sprite_buttons(player)
end
```

Note that we only need to save the elements that we actually want to refer back to at some point. In our case, this is `main_frame`, `controls_slider`, `controls_textfield`, and `button_table`. With that done, we can then replace our long indexing chains with the reference to the element in the player's `storage` table. The tutorial won't list all of these occurences, but instead use our `on_gui_click` handler as an example. All in all, this technique should be applied to `build_sprite_buttons()`, `toggle_interface()`, `on_configuration_changed`, `on_gui_value_changed` and `on_gui_text_changed`.

As an example, this part of the `on_gui_click` handler code:

```lua
local player = game.get_player(event.player_index)
local controls_flow = player.gui.screen.ugg_main_frame.content_frame.controls_flow
controls_flow.ugg_controls_slider.enabled = player_storage.controls_active
controls_flow.ugg_controls_textfield.enabled = player_storage.controls_active
```

Needs to be changed to this:

```lua
player_storage.elements.controls_slider.enabled = player_storage.controls_active
player_storage.elements.controls_textfield.enabled = player_storage.controls_active
```

Lastly, and importantly, we need to make sure to clean up our `elements` table in `storage` correctly. Notably, when the interface is destroyed, the references should also be removed since they have become invalid. This is the case both when the interface is closed normally and when we run migrations. Thankfully, since both of those use `toggle_interface()`, we only need to update this one function, and it all works out:

```lua
local function toggle_interface(player)
    local player_storage = storage.players[player.index]
    local main_frame = player_storage.elements.main_frame

    if main_frame == nil then
        build_interface(player)
    else
        main_frame.destroy()
        player_storage.elements = {}
    end
end
```

And that's it for the chapterized part of this tutorial. If you took all these lessons to heart, you should be able to make some proper interfaces for your mod. There is however a loose collection of advanced topics related to creating GUIs in Factorio. They are not strictly necessary to know, and only relevant in specific situations, but maybe you'll be in need of one of them at some point. Feel free to take a look.

*You can download a snapshot of the mod at this point [here](https://github.com/ClaudeMetz/UntitledGuiGuide/raw/master/code/chapter-8/UntitledGuiGuide_1.1.8.zip).*
