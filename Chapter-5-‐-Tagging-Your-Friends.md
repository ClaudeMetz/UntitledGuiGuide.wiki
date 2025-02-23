These pristine buttons sure are pretty, but don't actually serve any purpose yet. Kind of a problematic situation for something the user is supposed to push. Let's give them something to do, and even learn a thing or two along the way.

What we're going to do is pretty straightforward: We'll let the user select one of the buttons by pressing them. The selected button is highlighted in yellow, the others remain as they are. There can only be one button selected at once. At the beginning, no button is selected.

What we need for that is another `storage` variable to store the name of the currently selected item in. We'll call it `selected_item` and it'll start off as `nil`, meaning nothing is selected at first. So, we expand the `torage` table initialization we do `on_player_created`:

```lua
storage.players[player.index] = { controls_active = true, button_count = 0, selected_item = nil }
```

Then, we need to make sure that the buttons reflect their selected-ness properly. We do this in the function that builds our buttons, by checking the content of our `storage` `selected_item` variable and assigning the appropriate style. Update the `build_sprite_buttons()`-function by adding the code decing which style to use when building each button:

```lua
local function build_sprite_buttons(player)
    [ ... ]
    for i = 1, number_of_buttons do
        local sprite_name = item_sprites[i]
        local button_style = (sprite_name == player_storage.selected_item) and "yellow_slot_button" or "slot_button"
        button_table.add{type="sprite-button", sprite=("item/" .. sprite_name), style=button_style}
    end
end
```

Now, we get onto the part where we react to the user clicking on one of the buttons. Should be similar to what we do with our activation-button, right? Not quite, I'm afraid. The issue is that there's a variable number of buttons, and we need to be able to distinguish them in the `on_gui_click` event handler. In this particular case, we *could* read the sprite on the button that's clicked and determine which one it is that way. That kind of approach will not work in every case though, so in the context of this tutorial, we'll use a more generic one: [tags](https://lua-api.factorio.com/latest/classes/LuaGuiElement.html#tags).

[Tags](https://lua-api.factorio.com/latest/concepts/Tags.html) are a simple way of attaching primitive Lua values to any GUI element. We can use them to add any kind of identifying information to our element, which is incredibly useful. Note that tags were only added with [Factorio 1.1](https://wiki.factorio.com/Version_history/1.1.0#1.1.0), so many older mods don't use them. The go-to way to store this information was to concatenate the data into a string and use it as the name of the element. This older approach is not recommended practice anymore, you should definitely use tags. Just know that when you look at other mods, there is a reason for why they cram so much data into the element name.

Tags are really simple to use, you just set them when creating the element. In our case, we just need a tag that contains the name of the item that the button represents. We give the tag a name (just `item_name` in our case) and associate the appropriate value to it. In addition, we add a tag called `action` that tells our event handler later on which kind of button this is in general. So, we add these two tags to our button creation as follows:

```lua
button_table.add{type="sprite-button", sprite=("item/" .. sprite_name), tags={action="ugg_select_button", item_name=sprite_name}, style=button_style}
```

There's two more things that are important to note here. First, we couldn't use the exact same name for all of our buttons, ie. give them all the `ugg_select_button` name. The game doesn't allow two elements with the same parent to have identical names, as that would obviously break our ability to index them by name. So we need to put that name into a tag and not give it a 'proper' `name` at all, which is just as valid. Second, we use the `action` moniker to indicate which group this button belongs to. This is by no means an entrenched convention; You can use any tag name you like. Just make sure that it doesn't collide with other mods' usage of tags, as again, your `on_gui_click` event fires for any mod's buttons, not just your own.

Finally, we can get to the event handler itself, which is mostly straightforward. As we already have an `on_gui_click` handler, we can't add a second one, as that would override the first one. Instead, we need to expand our existing handler. This is the whole, updated handler, with some of the unchanged code left out:

```lua
script.on_event(defines.events.on_gui_click, function(event)
    if event.element.name == "ugg_controls_toggle" then
        [ ... ]
    elseif event.element.tags.action == "ugg_select_button" then
        local player = game.get_player(event.player_index)
        local player_storage = storage.players[player.index]

        local clicked_item_name = event.element.tags.item_name
        player_storage.selected_item = clicked_item_name

        build_sprite_buttons(player)
    end
end)
```

After making sure we react to the right event by checking the `action` tag, we first extract the item name of the clicked element from the `tags` we attached previously. Then, we save that to our `selected_item` variable we added to `storage`. Lastly, we use our handy `build_sprite_buttons()`-function to refresh the list of buttons to reflect the new situation. Note how having a single function that refreshes our buttons saves us a bit of effort here. If we didn't have it, we'd need to manually iterate over the exisiting buttons, compare their tags and update the style accordingly. If you did everything right, your GUI will look something like this:

![Screenshot of frame with one button selected](https://github.com/ClaudeMetz/UntitledGuiGuide/blob/master/images/yellowness_selected.png?raw=true)

Now you know how to work with a variable amount of elements and how to use `tags` to your advantage. We only saw one use for `tags` here, they can be useful in many other situations a well, so don't hesitate to use them if you think they'd be useful. Next, it's time to go back and correct some of the 'mistakes' we made so far in this tutorial.

*You can download a snapshot of the mod at this point [here](https://github.com/ClaudeMetz/UntitledGuiGuide/raw/master/code/chapter-5/UntitledGuiGuide_1.1.5.zip).*
