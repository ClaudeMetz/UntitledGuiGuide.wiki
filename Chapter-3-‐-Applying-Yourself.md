At this point, you know how to create elements and how to hook up event listeners to them, but only barely. This chapter will apply what was shown before to a new situation, and bring up a new concept here or there. We'll add an interactive slider and textfield to give our lonely button a purpose and some company. We want to add them right next to the button, which is where our previously added flow named `controls_flow` comes in handy. Add the following two lines to the bottom of the `on_player_created` handler:

```lua
controls_flow.add{type="slider", name="ugg_controls_slider", value=0, minimum_value=0, maximum_value=#item_sprites, style="notched_slider"}
controls_flow.add{type="textfield", name="ugg_controls_textfield", text="0", numeric=true, allow_decimal=false, allow_negative=false, style="ugg_controls_textfield"}
```

The process for creating these elements is very similar to the one for our previous elements. We take a look at [LuaGuiElement.add](https://lua-api.factorio.com/latest/classes/LuaGuiElement.html#add) to see what arguments are needed for the desired type of element and fill them in. In our case, we want a slider and a textfield that mirror each other's value. Note that we set our textfield to only allow positive integer numbers, as that is what the slider itself can represent.

The `maximum_value` of our slider is determined by the number of elements in the `item_sprites` array. We'll start using this in the next chapter, but we put it in place now. Setting `maximum_value` depending on the size of the array instead of hard-coding it allows us to only modify the array itself, and the interface will adjust.

The array itself is defined outside any events in a file-local variable. This allows us to read it from any of our events, eliminating the need to duplicate it. Be careful though: You can only do this for variables that you don't modify in your events; They have to be treated as read-only. Otherwise, your game will desync and crash. Any mutable data needs to be saved to `storage`, as explained on the [wiki](https://wiki.factorio.com/Tutorial:Scripting#Saving_data_&_the_global_table). This is how the array is defined:

```lua
local item_sprites = {"inserter", "transport-belt", "stone-furnace", "assembling-machine-3", "storage-chest", "sulfur", "utility-science-pack", "laser-turret"}
```

Running this then code will make our little window look like this:

![Screenshot of frame with slider and textfield](https://github.com/ClaudeMetz/UntitledGuiGuide/blob/master/images/slider_active.png?raw=true)

If you interact with this interface, you'll quickly notice that when you move the slider, the textfield doesn't update, and vice-versa. This is because these two elements are essentially separate in the eye of the game. They look like they belong together, but we need to implement the desired behavior ourselves. Also, our button still works as before, but it'd make more sense if we could actually use it to enable and disable the slider and textbox. Let's start by making the button do some work.

For this, we'll need to expand our `on_gui_click` handler, more specifically the part where we have actually verified that the user has actually clicked our button. The problem that comes up is that while the event provides a reference to the button that was clicked, it doesn't give us any other elements. We'll need to 'find' those ourselves. Add this code snippet towards the end of our `on_gui_click` handler:

```lua
local player = game.get_player(event.player_index)
local controls_flow = player.gui.screen.ugg_main_frame.content_frame.controls_flow
controls_flow.ugg_controls_slider.enabled = player_storage.controls_active
controls_flow.ugg_controls_textfield.enabled = player_storage.controls_active
```

This reveals why we gave our elements proper names, even in cases where they won't be checked against in any events: It allows us to get a reference to any element we want by following the nested structure of our interface, from the base element `screen` over frames and flows to our `controls_flow` element at last. With that, we can make one last jump to the slider and textfield and set their [enabled][(https://lua-api.factorio.com/latest/LuaGuiElement.html#LuaGuiElement.enabled](https://lua-api.factorio.com/latest/classes/LuaGuiElement.html#enabled))-state appropriately.

Now, this approach of grappling along the element tree is kind of tedious and fragile should you decide to move any elements around at a later point. There is an alternative apporach that saves references to the important elements in `storage` to easily retrieve them later, but we'll save that for chapter 8. The 'stateless' approach works well enough for our purposes though.

Load up these changes and push the button. It should now disable our control elements appropriately, making them look like this:

![Screenshot of frame with disabled slider and textfield](https://github.com/ClaudeMetz/UntitledGuiGuide/blob/master/images/slider_inactive.png?raw=true)

With that done and working, we turn to syncing up our slider and textfield. To do that, we'll need to listen to their respective events and adjust appropriately. All the techniques used here have been shown already, so feel free to try to try building it yourself first; it's good practice.

```lua
script.on_event(defines.events.on_gui_value_changed, function(event)
    if event.element.name == "ugg_controls_slider" then
        local player = game.get_player(event.player_index)
        local player_storage = storage.players[player.index]

        local new_button_count = event.element.slider_value
        player_storage.button_count = new_button_count

        local controls_flow = player.gui.screen.ugg_main_frame.content_frame.controls_flow
        controls_flow.ugg_controls_textfield.text = tostring(new_button_count)
    end
end)

script.on_event(defines.events.on_gui_text_changed, function(event)
    if event.element.name == "ugg_controls_textfield" then
        local player = game.get_player(event.player_index)
        local player_storage = storage.players[player.index]

        local new_button_count = tonumber(event.element.text) or 0
        local capped_button_count = math.min(new_button_count, #item_sprites)
        player_storage.button_count = capped_button_count

        local controls_flow = player.gui.screen.ugg_main_frame.content_frame.controls_flow
        controls_flow.ugg_controls_slider.slider_value = capped_button_count
    end
end)
```

The proceedure for both is similar: First, we need to make sure the event we recieved was for one of our elements in the first place, which is done by checking its `name`. Then, we aquire reference to the `player` and to their table in `storage`, as we'll need them both. After that, we need to extract and retain the new value of the slider or textfield. For the slider, this is straightforward. As it is already guaranteed to be between our minimum of `0` and our maximum of `#item_sprites`, we can just save it to `storage` straight away.

For the textfield, we'll need to apply some more input sanitization. The options we chose when creating the textfield already guarantee that it can only contain positive integers, but it doesn't limit their range at all. Before that though, we should make sure there's any number in the textfield in the first place. If not, we default to `0`. If there is indeed a number in it, we need to make sure to limit it to a maximum value of `#item_sprites`, which we can do using `math.min()`.

Lastly, we climb through our element hierarchy again to reach the other element inside the `controls_flow`, allowing us to set its value to the newly selected one. In this particular case, there is an easier way to get through the other element: Using [.parent](https://lua-api.factorio.com/latest/classes/LuaGuiElement.html#parent) on the element that was changed to get to `controls_flow` right away. As an example, to get to the textfield in the slider handler, we could do `event.element.parent.ugg_controls_textfield`. This general approach is an alternative to reaching an element by starting at `screen`, but it is not applicable to every situation.

You'll have noticed that we also saved the value of our slider/textfield to a new `storage` variable called `button_count`, which will come in useful in the next chapter. Same as with `controls_active`, we need to initialize a value for that field in `on_player_created`, so we add it in the appropriate spot:

```lua
storage.players[player.index] = { controls_active = true, button_count = 0 }
```

Now, we can play with our new controls and they'll mirror each other properly. How neat is that. There are other things that we could add to make the interaction even cleaner, like making sure the textfield always shows a number that's within the range of the slider, but for this tutorial, we'll stop here.

And that's it for this chapter, hopefully it has made you more confident in how to build interfaces and handle their events. In the next chapter, we'll be expanding our interface with a variable amount of buttons and learn how to best deal with such a situation.

*You can download a snapshot of the mod at this point [here](https://github.com/ClaudeMetz/UntitledGuiGuide/raw/master/code/chapter-3/UntitledGuiGuide_1.1.3.zip).*
