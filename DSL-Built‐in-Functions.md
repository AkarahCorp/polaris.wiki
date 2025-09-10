# number
#### `sin(n: number) -> number`

Returns the sine of this number.

#### `cos(n: number) -> number`

Returns the cosine of this number.

#### `tan(n: number) -> number`

Returns the tangent of this number.

#### `sqrt(n: number) -> number`

Returns the square root of this number.

#### `floor(n: number) -> number`

Returns the lowest nearest integer.

#### `ceil(n: number) -> number`

Returns the highest nearest integer.

#### `round(n: number) -> number`

Returns the nearest integer.

#### `add(lhs: number, rhs: number) -> number`

Returns the sum of two numbers.

#### `rem(lhs: number, rhs: number) -> number`

Returns the remainder of two numbers.

#### `cbrt(n: number) -> number`

Returns the cube root of this number.

#### `sub(lhs: number, rhs: number) -> number`

Returns the difference of two numbers.

#### `div(lhs: number, rhs: number) -> number`

Returns the quotient of two numbers.

#### `mul(lhs: number, rhs: number) -> number`

Returns the product of two numbers.

#### `round_to(n: number, factor: number) -> number`

Returns the nearest multiple of the provided factor.




# string
#### `size(this: string) -> number`

Returns the length of the string.

#### `replace(this: string, target: string, sequence: string) -> string`

Replaces a substring with another.

#### `split(this: string, regex: string) -> list[string]`

Splits a string into a list, delimited based on the regex.

#### `add(this: string, concat: any) -> string`

Returns a new string, concatenating 2 strings.

#### `trim(this: string) -> string`

Removes starting and ending whitespace.

#### `parse_number(this: string) -> nullable[number]`

Attempts to parse a string into a number.

#### `starts_with(this: string, content: string) -> boolean`

Checks if a string starts with a substring.




# boolean



# list
#### `size<T>(this: list[T]) -> number`

Returns the length of the list.

#### `get<T>(this: list[T], index: number) -> nullable[T]`

Gets a value from the list.

#### `copy<T>(this: list[T]) -> list[T]`

Creates a copy of the provided list.

#### `add<T>(this: list[T], value: T) -> void`

Adds a new value to the list.

#### `map<T, U>(this: list[T], mapper: function(T) -> U) -> list[U]`

Returns a new list with the result of the mapping function for each element of this list.

#### `contains<T>(this: list[T], value: T) -> boolean`

Returns true if the list contains the provided value.

#### `filter<T>(this: list[T], predicate: function(T) -> boolean) -> list[T]`

Returns a new list, without any elements of this list that don't match the predicate.

#### `create<T>() -> list[T]`

Creates a new empty list.

#### `add_all<T>(this: list[T], values: list[T]) -> void`

Adds all contents from the second list, into the first.

#### `dedup<T>(this: list[T]) -> list[T]`

Creates a copy of the provided list with no duplicate entries.




# dict
#### `get<K, V>(dictionary: dict[K, V], key: K) -> nullable[V]`

Gets a value from the dictionary.

#### `put<K, V>(dictionary: dict[K, V], key: K, value: V) -> void`

Inserts a value into the dictionary.

#### `create<K, V>() -> dict[K, V]`

Creates a new empty dictionary.

#### `get_or_throw<K, V>(dictionary: dict[K, V], key: K) -> V`

Gets a value from the dictionary, throwing if the value is not present.




# nullable
#### `map<T>(value: nullable[T], callback: function(T) -> T) -> nullable[T]`

If the value inside is present, it will return a new nullable instance with the value returned from the callback. Otherwise, it will return an empty nullable instance.

#### `of<T>(value: T) -> nullable[T]`

Creates a nullable instance with a value inside.

#### `empty<T>() -> nullable[T]`

Creates an empty nullable instance.

#### `unwrap<T>(value: nullable[T]) -> T`

Unwraps the value inside, throwing an exception if it is null.

#### `is_null(value: nullable[any]) -> boolean`

Returns true if the value inside is null.

#### `is_nonnull(value: nullable[any]) -> boolean`

Returns true if the value inside is not null.

#### `if_present<T>(value: nullable[T], callback: function(T) -> void) -> void`

Runs the callback if the value inside is not null.

#### `or_else<T>(value: nullable[T], alternative: T) -> T`

If this value is present, returns the value inside of this nullable. Otherwise, it will return the alternative provided.




# vector
#### `add(lhs: vector, rhs: vector) -> vector`

Adds two vectors together, returning a new one with the sum.

#### `x(v: vector) -> number`

Gets the X component of this vector.

#### `z(v: vector) -> number`

Gets the Z component of this vector.

#### `y(v: vector) -> number`

Gets the Y component of this vector.

#### `distance(lhs: vector, rhs: vector) -> number`

Returns the distance between this and another vector.

#### `multiply(lhs: vector, rhs: vector) -> vector`

Multiplies two vectors together element-wise, returning a new vector.

#### `normalize(vec: vector) -> vector`

Returns a normalized copy of this vector.

#### `with_x(vec: vector, value: number) -> vector`

Returns a new copy of this vector, with the new X component specified.

#### `with_y(vec: vector, value: number) -> vector`

Returns a new copy of this vector, with the new Y component specified.

#### `with_z(vec: vector, value: number) -> vector`

Returns a new copy of this vector, with the new Z component specified.




# world
#### `entities(this: world) -> list[entity]`

Returns the inventory present in the block at the given position. Returns null if the block is not a container.

#### `set_block(this: world, position: vector, block_type: identifier, block_state?: dict[string, any], update?: boolean) -> void`

Sets a block in this world of the given type. If no state is provided, the default state will be used.

#### `block_at(this: world, position: vector) -> identifier`

Returns the block ID at the given position. If the block is empty, it will return `minecraft:air`.

#### `block_state_at(this: world, position: vector) -> dict[string, any]`

Returns the state of the block at the given position. If no block is present, it will return an empty dictionary.

#### `block_inventory_at(this: world, position: vector) -> nullable[inventory]`

Returns the inventory present in the block at the given position. Returns null if the block is not a container.

#### `spawn_hologram(this: world, position: vector, text: text) -> entity`

Returns the inventory present in the block at the given position. Returns null if the block is not a container.

#### `spawn_entity(world: world, type: identifier, position: vector) -> entity`

Sets an item tag on the item, held with the key provided.

#### `particle__single(world: world, particle: particle, position: vector) -> void`

Creates a singular particle in the position provided.

#### `particle__line(world: world, particle: particle, position1: vector, position2: vector, step?: number) -> void`

Creates a line of particles between the two positions provided. By default, the step is half a block.




# entity
#### `name(this: entity) -> string`

Gets the name of the provided entity.

#### `remove(this: entity) -> void`

Removes the entity.

#### `type(this: entity) -> identifier`

Returns the entity type of this entity.

#### `position(this: entity) -> vector`

Returns the position of this entity.

#### `owner(this: entity) -> nullable[uuid]`

Returns the owner of the entity if it is an item entity. Could still be null if the item entity has no owner.

#### `direction(this: entity) -> vector`

Returns the direction of this entity, in the form of an X/Y/Z vector.

#### `tag(entity: entity, key: string) -> nullable[any]`

Gets a custom item tag from the item, based on the key provided.

#### `item(this: entity) -> nullable[item]`

Returns the item of this entity if it is an item entity.

#### `stat(this: entity, stat: string) -> number`

Gets the stat key for the given player, returning 0.0 as a default.

#### `uuid(this: entity) -> uuid`

Returns the UUID of the entity.

#### `stats(this: entity) -> stat_obj`

Gets the stat key for the given player, returning 0.0 as a default.

#### `world(this: entity) -> world`

Gets the world the entity is located in.

#### `pitch(this: entity) -> number`

Returns the direction of this entity, in the form of an X/Y/Z vector.

#### `teleport(this: entity, position: vector) -> void`

Teleports the entity to the given position.

#### `play_sound(this: entity, sound: identifier, pitch?: number, volume?: number) -> void`

Play a sound to a player.

#### `damage(this: entity, health: number) -> void`

Sets the health of the entity.

#### `inventory(this: entity) -> inventory`

Gets the inventory of the entity, returning a 0-slot inventory if it is not a player.

#### `yaw(this: entity) -> number`

Returns the direction of this entity, in the form of an X/Y/Z vector.

#### `set_name(this: entity, name: text) -> void`

Sets the name of the given entity.

#### `health(this: entity) -> number`

Gets the current health of the entity.

#### `set_tag(entity: entity, key: string, value: any) -> void`

Sets an item tag on the item, held with the key provided.

#### `temp_data(this: entity) -> store`

Gets the temporary data store associated with this entity.

#### `save_data(this: entity) -> store`

Gets the persistent data store associated with this entity. If not used on a player, this will return the temporary data store instead.

#### `set_direction(this: entity, pitch: number, yaw: number) -> void`

Returns the direction of this entity, in the form of an X/Y/Z vector.

#### `set_invulnerable_time(this: entity, time: number) -> void`

Returns the direction of this entity, in the form of an X/Y/Z vector.

#### `send_message(this: entity, message: text) -> void`

Sends a message in the chat of the player provided.

#### `send_actionbar(this: entity, message: text) -> void`

Sends a message through the actionbar to the player provided.

#### `set_health(this: entity, health: number) -> void`

Sets the health of the entity.

#### `current_open_inventory(this: entity) -> nullable[inventory]`

Gets the open inventory of the entity.

#### `open_inventory(this: entity, inv: inventory) -> void`

Opens an inventory for the player.

#### `set_attribute(this: entity, attribute: identifier, value: number) -> void`

Sets the base value of the given attribute on the entity.

#### `add_stats(this: entity, stats: stat_obj) -> void`

Adds the stats in the stat object to a player entity.

#### `set_sidebar(this: entity, lines: list[text]) -> void`

Sets the lines of the sidebar of the given player.

#### `selected_slot(this: entity) -> number`

Returns the selected slot in the hotbar of the entity.

#### `spawn_owned_item(this: entity, item: item, position: vector) -> void`

Creates a new item entity owned by this entity, with specified item and position.

#### `set_velocity(this: entity, velocity: vector) -> void`

Sets the velocity of the player to the velocity provided.

#### `set_cursor_item(this: entity, item: item) -> void`

Returns the selected slot in the hotbar of the entity.

#### `cursor_item(this: entity) -> item`

Get the item on the player's inventory cursor, if present.




# store
#### `get(this: store, key: string) -> nullable[any]`

Sets the value associated with the key inside of this data store.

#### `set(this: store, key: string, value: any) -> void`

Gets the value associated with the key inside of this data store.




# identifier



# inventory
#### `items(this: inventory) -> list[item]`

Gets all items of this inventory in a list.

#### `name(this: inventory) -> text`

Gets the name of a custom inventory.

#### `remove(this: inventory, slot: item) -> void`

Removes the item provided. The item count is used as the amount to remove.

#### `has(this: inventory, item: item) -> boolean`

Returns if the inventory has the item provided.

#### `set_name(this: inventory, name: text) -> void`

Sets the name of a custom inventory.

#### `get_slot(this: inventory, slot: number) -> item`

Returns the item provided in the given slot of this inventory.

#### `remove_with_results(this: inventory, slot: item) -> list[item]`

Removes the item provided, and creates a list of items removed.

#### `set_slot(this: inventory, slot: number, item: item) -> void`

Sets the item provided in the given slot of this inventory.

#### `has_room_for(this: inventory, item: item) -> boolean`

Checks if a player has room for an item.

#### `add_item(this: inventory, item: item) -> void`

Adds a new item to the inventory if there is room for it.

#### `cancel_clicks(this: inventory) -> void`

If this is a custom inventory, this will no longer be able to be manipulated by players.

#### `set_items(this: inventory, items: list[item]) -> void`

Sets all items of this inventory to the list provided.




# item
#### `name(item: item) -> string`

Gets the name of the base item.

#### `update(item: item, context: nullable[entity]) -> void`

Reinstantiates the item, optionally with the entity as context.

#### `id(item: item) -> identifier`

Gets the ID of the item stack.

#### `tag(item: item, key: string) -> nullable[any]`

Gets a custom item tag from the item, based on the key provided.

#### `amount(item: item) -> number`

Returns the amount of items in the item stack.

#### `stats(item: item, entity: nullable[entity]) -> stat_obj`

Returns the stats associated with this item.

#### `lore(item: item) -> list[text]`

Gets the current lore of the item stack.

#### `set_name(item: item, name: text) -> void`

Sets the name of the item stack.

#### `set_lore(item: item, lore: list[text]) -> void`

Sets the lore of the item stack.

#### `set_tag(item: item, key: string, value: any) -> void`

Sets an item tag on the item, held with the key provided.

#### `remove_tag(item: item, key: string) -> void`

Removes the item tag on the item with the key provided.

#### `set_amount(item: item, amount: number) -> void`

Sets the amount of items in the item stack.




# text
#### `add(base: text, concat: any) -> text`

Returns a new string, concatenating 2 strings.

#### `color(this: text, color: string) -> text`

Changes the color of the text to the hex code provided.

#### `contents(this: text) -> string`

Returns the action content of the text component.

#### `hover_item(this: text, hover_item: item) -> text`

Shows the item as a tooltip on hover.




# uuid



# cell
#### `get<T>(this: cell[T]) -> T`

Gets a value inside of the cell.

#### `set<T>(this: cell[T], value: T) -> void`

Sets the value inside of the cell.

#### `create<T>(value: T) -> cell[T]`

Creates a new cell.




# Global Namespace
#### `add<T, U>(lhs: T, rhs: U) -> T`

Adds two values together.

#### `range(min: number, max: number) -> list[number]`

Returns a list of numbers from the minimum to the maximum, inclusive.

#### `vector__create(x: number, y: number, z: number) -> vector`

Creates a new vector from X, Y, and Z components.

#### `string__create(v: any) -> string`

Creates a new string from the given value converted to a string.

#### `text__create(v: any) -> text`

Creates a new text from the given value converted to a string.

#### `identifier__create(namespace: string, path: string) -> identifier`

Returns a new identifier from the namespace and path provided. You may want to use the language builtin $identifier:path instead if the identifier is static.

#### `item__create(item_id: identifier, entity?: entity, application?: function(item) -> void) -> item`

Creates a new custom item, based on the identifier provided. If present, the application function will be invoked on the item after creation before returning the value.

#### `item__templated(item_id: identifier, template: identifier, entity?: entity, application?: function(item) -> void) -> item`

Creates a new custom item, based on the identifier provided, using the given item template. If present, the application function will be invoked on the item after creation before returning the value.

#### `inventory__create(slots: number, items?: list[item], name?: text) -> inventory`

Creates a new inventory with 27 slots, with the items and name provided.

#### `store__temp(key: string) -> store`

Returns the temporary data store with the associated name.

#### `store__save(key: string) -> store`

Returns the persistent data store with the associated name.

#### `nullable__of<T>(this: T) -> nullable[T]`

Returns a nullable instance with the given type.

#### `nullable__empty() -> nullable[any]`

Returns an empty nullable instance.

#### `identifier__parse(str: string) -> identifier`

Parses a string into an identifier.

#### `server__uptime() -> number`

Returns the number of ticks the server has been up.

#### `server__players() -> list[entity]`

Returns all players on the server.

#### `debug__log(s: any) -> void`

Logs a string to the console.

#### `number__random() -> number`

Returns a random number between 0 and 1.

#### `run_delayed(delay: number, runnable: function() -> void) -> void`

Runs a function, delayed by the amount of ticks provided.

#### `cell__create<T>(value: T) -> cell[T]`

Wraps a value in a cell.

#### `stat_obj__create(value: dict[string, number]) -> stat_obj`

Creates a new stats object from the provided dictionary.

#### `particle__create(type: identifier) -> particle`

Creates a new particle from an identifier.




