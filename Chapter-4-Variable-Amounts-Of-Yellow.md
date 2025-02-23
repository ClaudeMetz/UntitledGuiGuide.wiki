Our goal in this chapter is to put a row of sprite-buttons into our interface, each showing one of the item listed in the `item_sprites` table. In addition, we want to allow the user to choose how many of those buttons are shown to them. Lucky us, we already have the infrastructure in place to do this! Our 'slider and textfield'-combo does exactly this, and even saves the result to `global`. How handy.

Creating these buttons will require a somewhat different approach to what we did previously though. We can't just statically create those buttons as we'll need to take into account how many of them should be shown, and even adjust in reaction to user input. A popular solution to this problem is to, at the moment the desired amount of buttons changes, remove all the existing buttons and recreate the exact ones you need. This 'pave and rebuild' technique is pretty basic, but it's also simple to implement and reduces the code complexity quite significantly in some cases, even if it does cost some performance.

In this particular example, we could for example just go through the buttons and make the ones we don't want to show invisible. That would be simpler and better for performance. What this section is meant to illustrate though is how the 'pave and rebuild' approach works in general, because it will be your choice in certain situations. Imagine for example that you had these buttons, but you'd also need to adjust their appearence, sprite, tooltip and ordering. That is a ton of specific code to adjust your buttons, most of which will be very similar to the code you wrote for the initial construction of the buttons. It's vastly simpler to just delete all of them and just let the original code that builds the buttons do its job.

If that all sounds a bit confusing to you, maybe the implementation will make more sense. We'll start by laying the foundation for our row of buttons at the bottom of `on_player_created`:

```lua
local button_frame = content_frame.add{type="frame", name="button_frame", direction="horizontal", style="ugg_deep_frame"}
button_frame.add{type="table", name="button_table", column_count=#item_sprites, style="filter_slot_table"}
```

This code creates a frame with a particular style into which we layer a table that'll be home to our eventual buttons. You'll regularly encounter this type of layering of containers when creating GUIs, as it's often used in combination with particular styles to achieve a certain optical effect. Here, it's creating a dark box, similar to the player's main inventory.

We can do this part alongside the rest of our interface because it'll remain static. We'll always need a box to put our buttons into; That doesn't change, even if the buttons themselves will. Now comes the trick though: We'll use a function to build the buttons themselves. The call to the function gets put right after we create the button box in `on_player_created`:

```lua
build_sprite_buttons(player)
```

The function will be a file local one, as our intention is to call it from more than one event handler. This has an influence on how we structure the function, and we'll see why shortly. Let's go through it first though:

```lua
local function build_sprite_buttons(player)
    local player_global = global.players[player.index]

    local button_table = player.gui.screen.ugg_main_frame.content_frame.button_frame.button_table
    button_table.clear()

    local number_of_buttons = player_global.button_count
    for i = 1, number_of_buttons do
        local sprite_name = item_sprites[i]
        button_table.add{type="sprite-button", sprite=("item/" .. sprite_name), style="recipe_slot_button"}
    end
end
```

The first order of business is to aquire a reference to the player's table in `global` as we'll need that later on. Then, we need to fetch the `table`-element our buttons go into, the process for which should be familiar to you by now. Once we have that, we need to [clear()](https://lua-api.factorio.com/latest/LuaGuiElement.html#LuaGuiElement.clear) it, which removes any elements that the `table`-element contains. The first time this function is called, there will obviously not be anything in it, but that's fine. This is for when we call the function later on to have it apply the 'pave and rebuild'-technique.

Then, we come to the construction of the buttons. We'll want to have exactly as many as the user configures, which is why we extract the `button_count` value we stored in `global` earlier. The fact that we can easily retrieve this value in this unrelated function is one of the main reasons we want to save that number in `global`. It allows us to call the function from anywhere at any point, without needing to give it any parameters except a reference to the `player`, and it can gather what it needs itself. This makes this a very convenient method because just adding a simple function call anywhere without any preparation will do the trick.

Finally, there's the actual construction of the buttons. We loop through our list, up to the number of buttons the user wants to see. We first get the appropriate name from `item_sprites` using our running index. After that, we add the GUI element by configuring the proper `type`, a `sprite` that needs to be [formatted](https://lua-api.factorio.com/latest/Concepts.html#SpritePath) first by prefixing `item/`, and an appropriate `style`.

Now that we have this handy function, all we need to do is to make sure that we call it when the desired amount of buttons changes, which is at the end of both the `on_gui_value_changed` and `on_gui_text_changed`. Go ahead and add the function call from above to both of those, then load these changes and play with the slider. It should look like this:

![Screenshot of frame with some buttons shown](https://github.com/ClaudeMetz/UntitledGuiGuide/blob/master/images/yellowness_achieved.png?raw=true)

The buttons will pop in and out of existence as you move the slider. Isn't that satisfying. What's also satisfying is how these buttons will come in useful in the next chapter, illustrating how to work with a variable amount of similar buttons.

*You can download a snapshot of the mod at this point [here](https://github.com/ClaudeMetz/UntitledGuiGuide/raw/master/code/chapter-4/UntitledGuiGuide_1.1.4.zip).*
