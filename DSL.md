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

### Custom Entity Events
- `entity.spawn` - Executed when an entity spawns in the world. Specified in the `spawn` entity event field.
- `entity.take_damage` - Executed when an entity takes damage. Specified in the `take_damage` entity event field.
- `entity.player_attack` - Executed when an entity is attacked by a player. Specified in the `player_attack` entity event field.
- `entity.player_kill` - Executed when an entity is killed by a player. Specified in the `player_kill` entity event field.
- `entity.tick` - Executed when an entity ticks. Specified in the `tick` entity event field.
- `entity.death` - Executed when an entity dies. Specified in the `death` entity event field.
- `entity.interact` - Executed when a player right clicks an entity. Specified in the `interact` entity event field.

### Item Events
- `item.left_click` - Executed when a player left clicks with a custom item. Specified in the `left_click` item event.
- `item.right_click` - Executed when a player right clicks with a custom item. Specified in the `right_click` item event.
- `item.menu_click` - Executed when a player clicks a custom item in a custom inventory. Specified in the `menu_click` item event.
