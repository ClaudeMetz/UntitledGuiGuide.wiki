Most interfaces will want to present both data *and* allow to user to interact with it. To allow for this interaction, you can add control surfaces like buttons, sliders, or textfields. When the user interacts with these, the game fires the appropriate event that you'll be able to catch. We'll start simple and add a button to our frame by adding this code to our `on_player_created` event:

```lua
local content_frame = main_frame.add{type="frame", name="content_frame", direction="vertical", style="ugg_content_frame"}
local controls_flow = content_frame.add{type="flow", name="controls_flow", direction="horizontal", style="ugg_controls_flow"}

controls_flow.add{type="button", name="ugg_controls_toggle", caption={"ugg.deactivate"}}
```

In the first two lines, before creating the button itself, we add a couple of additional elements into which we nest our actual button. These are not necessary for our button to work, but they serve a purpose nonetheless. The first one, called `content_frame`, has a particular style (`"inside_shallow_frame_with_padding"`), which is just used to make the interface look the way it should, with a lighter, inlaid square to put our content into. Then, we add another layer called `controls_flow` which we'll use later on. You can tune out those two elements for now, they aren't relevant for the button itself.

The creation of the button itself will probably seem straightforward to you by now. We add an element of a certain `type`, with a certain `caption`, and we also give it a `name` in this instance. The prefix `ugg` in the button name is necessary to be able to detect it properly in the `on_gui_click` event as you'll see very soon. Running this code should produce a window that looks like this:

![Screenshot of frame with button](https://github.com/ClaudeMetz/UntitledGuiGuide/blob/master/images/button_operational.png?raw=true)

Now, building an interface is cool and all, but most of the time the purpose of the GUI is for the user to manipulate data of some kind. An example of this would be to allow the user to change a setting. That data needs to be retained somewhere, and Factorio has just the place for you: the [global](https://lua-api.factorio.com/latest/Global.html) table. If you're not familiar with `global`, please refer to the ['Before you get started'](https://github.com/ClaudeMetz/UntitledGuiGuide/wiki/Before-You-Get-Started) section to learn more before you proceed.

For now, we'll be using the `global` table to store a single variable called `controls_active`, which represents the current state of our button. If `controls_active` is `true`, the button will show `Deactivate`, and if it's `false`, the button will show `Activate`. Why we gave it that name will become clear later on.

You might remember from earlier that every player has their own set of GUIs. What follows from this is that each player needs their own set of GUI variables. You can't save `controls_active` straight to `global` because you need to make sure that every player gets their own instance of that variable. To do that, we need to give each player a dedicated table in `global`. This happens in two steps: When the mod is first loaded, we add a `players` table to `global` within which our individual player tables will be placed. This needs to be done [on_init](https://lua-api.factorio.com/latest/LuaBootstrap.html#LuaBootstrap.on_init):

```lua
script.on_init(function()
    global.players = {}
end)
```

This is how the code for it would normally look like. In the case of this tutorial however, the bare-bones mod you downloaded already included a small `on_init` handler to disable freeplay's intro cutscene. What's important to know is that you can't register for the same event twice, otherwise you'll just overwrite the first handler with the second. So in this case, you'll need to add the line "`global.players = {}`" to the existing `on_init` handler instead of creating a new one.

Then, for each player that joins, we need to give them their own table in `global`. We have already registered the perfect event to do so: `on_player_created`, to the beginning of which (right after we grab our reference to `player`) we'll add the following line:

```lua
global.players[player.index] = { controls_active = true }
```

This does two things at once: It creates the player's table in `global` *and* initializes our `controls_active` variable to `true` right away. We index `global.players` with the player's index, as that is an easy and unique way to identify players, and it's also what every GUI event provides us with by default.

With that out of the way, we can finally get to registering our [on_gui_click](https://lua-api.factorio.com/latest/events.html#on_gui_click) event handler. Inside that handler, we'll have the button click flip our `controls_active` boolean:

```lua
script.on_event(defines.events.on_gui_click, function(event)
    if event.element.name == "ugg_controls_toggle" then
        local player_global = global.players[event.player_index]
        player_global.controls_active = not player_global.controls_active

        local control_toggle = event.element
        control_toggle.caption = (player_global.controls_active) and {"ugg.deactivate"} or {"ugg.activate"}
    end
end)
```

The first line of the handler is important, as it makes sure we're even reacting to the right event. It checks the `name` of the element that was clicked on, and only if it matches the one *we* created does it run its code. This check is necessary because when we register for the `on_gui_click` event, we register for *all* clicks, even the ones on other mods's GUIs.

The remaining code is pretty straightforward. We get the specific `global` table of the player whose button this is and flip the value of `controls_active`. If it was `true` before, it'll be `false` after, and vice-versa. Then, we want to change the caption on the `control_toggle` button. Thankfully, the event provides us with the element that was clicked, so we can easily get to it. We decide which of the two possible captions we'll show depending on the new value of `controls_active`. Bippity bop, we're done. We have a button that actually does something. Even if it's pretty useless for now. Go ahead and play with it. You've earned it.

*You can download a snapshot of the mod at this point [here](https://github.com/ClaudeMetz/UntitledGuiGuide/raw/master/code/chapter-2/UntitledGuiGuide_1.1.2.zip).*
