# Overview
Polaris' DSL allows you to script complex logic for your Minecraft server.

# Syntax
The DSL has a very simple syntax.

## Functions
Each script must be a function, or an event (see below for more details).

An example of a function is this:
```lua
function() -> void {

}
```

This is a function that takes in 0 parameters, and returns no value.

Each function file is representable by an **Identifier**, just like vanilla datapack functions are. 
For example, to call a function stored in `test/engine/dsl/hello.aka`, you would use `test:hello` for the resource location, or in a script, use `test.hello()`.

## Control Flow
```lua
if <condition> {
 ...
}
```
This is an if statement. It allows you to run a block of code if a condition is true.

```
foreach <variable> in <list> {

}
```
This is a `foreach` loop. The block of code will execute for every entry in the provided list, setting the provided variable to the currently running entry.

For example, in:
``` 
player = ...

foreach value in [1, 2, 3] {
  player->send_message(text.create(value))
}
```
This will send the player 3 messgaes: `1`, `2`, and `3`.

```
repeat <times> {

}
```
Sometimes you just want to repeat a certain number of times. This allows you to do that, repeating the codeblocks for the amount of times specified.

> **TIP**
> If you want to keep track of the index, it's recommended to use the `foreach` and `range` functions. For example:
> ```
> repeat 5 {
> 
> }
> ```
> can be replaced with:
> ```
> foreach idx in range(1, 5) {
> 
> }
> ```
# Events

Event scripts are created in this pattern:
```lua
event <event_name>(<parameters...>) -> void {
  // ...
}
```

Event scripts take in a parameter of the `event` type, with a valid event subtype.
A few events work implicitly, without needing to be declared, e.g `player.join`. Most events will need to be specified. 
For example, to specify a listener for when a custom entity is ticked, you must add an event script to it's `tick` field in it's `events` objects.

## Event Subtypes
### Player Events
- `player.join` - Executed when a player joins the server.
- `player.quit` - Executed when a player leaves the server.
- `player.hurt` - Executed when a player takes damage.
- `player.tick` - Executed every tick, for every player.
- `player.stat_tick` - Executed every time stats update for a player.

### Custom Entity Events
- `entity.spawn` - Executed when an entity spawns in the world. Specified in the `spawn` entity event field.
- `entity.take_damage` - Executed when an entity takes damage. Specified in the `take_damage` entity event field.
- `entity.player_attack` - Executed when an entity is attacked by a player. Specified in the `player_attack` entity event field.
- `entity.player_kill` - Executed when an entity is killed by a player. Specified in the `player_kill` entity event field.
- `entity.tick` - Executed when an entity ticks. Specified in the `tick` entity event field.
- `entity.death` - Executed when an entity dies. Specified in the `death` entity event field.
- `entity.interact` - Executed when a player right clicks an entity. Specified in the `interact` entity event field.

### Item Events
- `item.left_click` - Executed when a player left clicks with a custom item.
- `item.right_click` - Executed when a player right clicks with a custom item.
- `item.menu_click` - Executed when a player clicks a custom item in a custom inventory.
- `item.get_stats` - Executed every time an items stats is calculated. This can be used for dynamically manipulating an items' stats.
