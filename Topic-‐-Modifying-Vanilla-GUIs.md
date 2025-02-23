It is a somewhat frequent occurence to want a mod to add to or modify an existing base-game interface for some reason, be it adding more functionality or showing additional information. If that occured to you, I have some bad news: You can't. At least not in the way you're probably thinking of. But there are a couple of ways to help you achieve your goals, which is what this topic is about.

Before we get to that, let's quickly go into why you can't modify vanilla interfaces. They look just like what us mods can do, right? Alas, they are programmed using a different backend, which is not even in Lua, but in C++. This alone makes them incompatible, but there's other reasons too. For one, the vanilla GUI toolset can use some widgets us mods can not, like the train schedule GUI for example having a list you can reorder by dragging. Also, modded interfaces are necessarily part of the game state due to the nature of mods, meaning they are saved and loaded alongside the game world. Vanilla interfaces don't have this restriction, allowing them some freedoms that would lead a mod to desync.

Now, the two general approaches 'modifying' vanilla GUIs are either replacing them entirely or attaching a relative element to them. We'll take a look at both.

## Building Your Own Replacement

This approach is what you could probably call 'The Nuclear Option': Nuke the vanilla interface in question entirely and completely replace it with your own. This is evidently quite a heavy solution if you only want to add a single button somewhere, but it might be the right choice in some situations as it gives you complete freedom in what you want to show.

Let's first have a look at the implementation, which is actually pretty straightforward. Say we want to replace the inserter GUI. The code for it would look something like this:

```lua
script.on_event(defines.events.on_gui_opened, function(event)
    if event.gui_type == defines.gui_type.entity and event.entity.type == "inserter" then
        local player = game.get_player(event.player_index)
        local custom_frame = player.gui.screen.add{type="frame", caption="Custom Inserter Interface"}
        player.opened = custom_frame
    end
end)
```

The basic idea is to catch the moment the player opens the interface we want to replace, jump in and close the original one while replacing it with our own. Do achieve this, we listen to the [on_gui_opened](https://lua-api.factorio.com/latest/events.html#on_gui_opened) event, which fires any time a GUI is opened, no matter if it's a base game or modded one.

Then, we need to make sure it's actually the one we want to replace. This is usually a two-step process, as we first need to check if the [gui_type](https://lua-api.factorio.com/latest/defines.html#defines.gui_type) of element matches, and then, depending on which type it is, do further, more detailed checks. In our case, since inserters are entities, we make sure the event fired for an entity, and if we know that, we can take a look at the actual entity and make sure it has the `inserter` type.

This means that depending on which interface you plan on replacing, this check will look different. If you're looking to replace the achievements interface, a simple check of `gui_type` will be enough. If it's a more broad GUI like our entity one above, you'll need additional checks. This is too complex to go into here, so make sure to have a look at the `on_gui_opened` documentation to figure out what your situation needs. As a side-note, it is also possible to replace other mods' GUIs this way by checking for the `custom` `gui_type` and then checking [LuaGuiElement.get_mod()](https://lua-api.factorio.com/latest/LuaGuiElement.html#LuaGuiElement.get_mod) and other properties on the element.

Once we made sure we got the right event, we can replace the GUI that was just opened. Do do this, we first build our replacement `frame`, which is more or less complex depending on the use case. Then, we make use of [player.opened](https://lua-api.factorio.com/latest/LuaControl.html#LuaControl.opened) by setting it to our own interface. The [main tutorial](https://github.com/ClaudeMetz/UntitledGuiGuide/wiki/Chapter-7-‐-Taking-a-Shortcut) explains this property in more detail, but in essence, setting a new element to `player.opened` lets the GUI that's currently open know that it should close, which is exactly what we want. You should also implement [on_gui_closed](https://lua-api.factorio.com/latest/events.html#on_gui_closed) for your own frame so it behaves as the user would expect. The tutorial linked above also goes into how you do this properly; we won't go into it here.

One decision that might come up is whether you'll want to build and destroy the interface every time, or whether to hide it after the first time it's opened and update it from there on out. The answer to this depends on the situation; If the GUI you replace is for an inserter for example, it's probably easier to just destroy and rebuild, since that way you won't need to adjust your interface every time a different inserter is clicked, as that can be a bit tedious. In other cases where the interface doesn't change much or at all between openings, it might be more economical to adjust it as neccessary. You be the judge.

Now, the price you pay for this ultimate flexibility can be quite steep. The time invested in faithfully recreating a vanilla interface can be quite significant, and you have to consider that you're agreeing to update your copy should the vanilla interface change. It's also worth mentioning that this can lead to conflicts with other mods, as two mods trying to replace the same vanilla interface will not work out well for one of them, needing additonal compatibility efforts.

The biggest showstopper with this approach can be something else entirely though. This topics intro mentioned that vanilla interfaces have capabilities that mods don't have access to. If you're looking to replace the train schedule GUI for example, you're just out of luck. You can't faithfully replace it because you don't have access to the list-element that can be reordered by dragging. Any solutions you'll come up with are likely to be worse, which makes it very hard to convince your potential users that your mod is worth it, considering the downsides it has.

## Using Relative Elements

A more lightweight solution to fully replacing a base-game interface are relative elements. They allow you to attach your own GUI to the sides of most vanilla interfaces. This obviously limits what you can accomplish as you're not able to actually modify anything the base game shows. Nonetheless, adding a button here or a piece of text there can be really powerful, and save you from more involved solutions.

There's not actually much else in terms of pros and cons, you'll know when your particular situation can be solved by using relative elements or not. So let's have a look at the implementation then. To illustrate, we'll simply attach every player's name to their inventory, so they don't forget. The code for it looks like this:

```lua
script.on_event(defines.events.on_player_created, function(event)
    local player = game.get_player(event.player_index)
    local anchor = {gui=defines.relative_gui_type.controller_gui, position=defines.relative_gui_position.top}
    local frame = player.gui.relative.add{type="frame", anchor=anchor}
    frame.add{type="label", caption=player.name}
end)
```

Adding a relative element is pretty similar to adding any other element. One important difference is that you'll have to `add` your element to the [LuaGui.relative](https://lua-api.factorio.com/latest/LuaGui.html#LuaGui.relative) top level element, instead of `screen` or any other you might be used to. The second one is that you need to specifiy a [GuiAnchor](https://lua-api.factorio.com/latest/Concepts.html#GuiAnchor) on the element you add to `.relative` so the game knows where it should attatch it to.

`GuiAnchor` has two main attributes that need to be set. The first one is called `gui` and needs to be one of the values listed in [defines.relative_gui_type](https://lua-api.factorio.com/latest/defines.html#defines.relative_gui_type). This is a list of the various types of vanilla interface that you can attach your GUI to. You'll need to read through it to find what the interface you are looking for is called. In our example, we used `controller_gui`, which refers to the player's inventory and crafting screen.

The second required attribute is `position`, which needs to be one of the four values of [defines.relative_gui_position](https://lua-api.factorio.com/latest/defines.html#defines.relative_gui_position). They simply specify which of the four sides of the target GUI should your custom element attach to. It'll always attach it to the top of the right and left sides, and to the left of the top and bottom sides. As the GUI element you add is a totally standard one besides the `anchor`, you can use standard style attributes like [LuaStyle.margin](https://lua-api.factorio.com/latest/LuaStyle.html#LuaStyle.margin) to adjust the position of your elements as you prefer.

Loading up this piece of code then will give every player that joins a nametag like this one:

![Screenshot of text relative to player GUI](https://github.com/ClaudeMetz/UntitledGuiGuide/blob/master/images/relative_gui.png?raw=true)

There are a lot of possibilities this system affords you, like specifying `type` and `name(s)` on your `GuiAnchor`, which you can use to refine your placement. Feel free to play around with it to achieve the desired results.
