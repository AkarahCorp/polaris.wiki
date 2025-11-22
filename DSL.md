# Overview
Polaris' DSL allows you to script complex logic for your Minecraft server.

# Syntax
The DSL has a very simple syntax.

## Functions
Each script must have a function, an event (see below for more details), or a struct. 

An example of a function is this:
```lua
function $test:hello() -> void {

}
```

This is a function under the identifier `test:hello` that takes in 0 parameters, and returns no value.

Each function is nameable by an **Identifier**, just like vanilla datapack functions are. 
For example, to call a function named `test:hello`, use `test.hello()` when coding.

You can also simplify calls by using `->` syntax.

For example, `a->b(c)` calls function `b` with the parameters `(a, c)`.

This syntax is actually required in some situations, for example with built-in functions.

## Comments
You can insert comments in your code using `#`. 
All contents after a `#` will be ignored until the next line.

## Operators
Polaris provides you with several operators to do things with.

`->` is an example of one operator, but there are many more.

### Arithmetic
You can perform basic arithmetic using `+`, `-`, `*`, and `/`.

```lua
function $test:hello() {
  x = 10
  y = x + 5
  debug.log(y) # 15
}
```
This also applies to `-` for subtraction, `*` for multiplication, and `/` for division.

### Comparison
You can perform comparison with `==`, `!=`, `>`, `<`, `>=`, and `<=`.

```lua
function $test:hello() {
  x = 10
  y = 20
  debug.log(x == y) # false
  debug.log(x != y) # true
  debug.log(x > y) # false
  debug.log(x < y) # true
}
```

- `==` represents equality
- `!=` represents non-equality
- `>` represents a number being greater than another
- `<` represents a number being lesser than another
- `>=` and `<=` mean the same as their `>` and `<` counterparts, but also returning true if they're equal

### Passing Operator
Polaris supports a form of UFCS. This means that you can call a function as `f(x, y)` or `x->f(y)`. If you are doing a simpler call such as `x->f`, you may omit the parenthesis.

This can be used for chaining operations.

## Control Flow
```lua
if <condition> {
 ...
}
```
This is an if statement. It allows you to run a block of code if a condition is true.

```lua
for <variable> in <list> {

}
```
This is a `foreach` loop. The block of code will execute for every entry in the provided list, setting the provided variable to the currently running entry.

For example, in:
``` lua
player = ...

foreach value in [1, 2, 3] {
  player->send_message(text.create(value))
}
```
This will send the player 3 messgaes: `1`, `2`, and `3`.

```lua
repeat <times> {

}
```
Sometimes you just want to repeat a certain number of times. This allows you to do that, repeating the codeblocks for the amount of times specified.

> **TIP**
> If you want to keep track of the index, it's recommended to use the `foreach` and `range` functions. For example:
> ```lua
> repeat 5 {
> 
> }
> ```
> can be replaced with:
> ```lua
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

# Datatypes
Polaris has several data-types you can take advantage of.

Note that Polaris is statically typed, which means every value has a specific type that can't be modified.
For example,
```lua
my_var = 10
```
`my_var` has a type of `number`.

# Primitives
Polaris has a handful of primitive types.
- `number`, for the technically inclined this is a 64-bit floating point unit. For laymen, this is simply a decimal number.
- `string` is a series of characters, akin to a line of text.
- `boolean` is a value that is either `true` or `false`, usuable in `if` conditions.

# Composable Types
Some types can be composed.
- `list[T]` is multiple values of type `T` in one place. For example, `[1, 2, 3]` is a `list[number]`.
- `dict[K, V]` is a key to value mapping, where you can put in a key and get a value out. For example, a `{ "hello": 10 }` is a `dict[string, number]`.
- `nullable[T]` can represent the absence of a value. For example, a `nullable[number]` is either `null` or a value of type `number`. You have to use one of it's helper methods to access the value inside.

# Minecraft Primitives
- `text` is a text component. See https://minecraft.wiki/w/Text_component_format

# Structures
Sometimes you want to store data in a more structured way.

For example, you want to store a 2d point.

While you can do this:
```lua
function $test:main() -> void {
 px = 10
 py = 20
}
```

You can use a structure to define a Point.

```lua
struct $test:point {
 x: number,
 y: number
}
```

Generally, a structure has a series of fields, each with a name and a type.

Fields can also be given a default value to use as a fallback.
Note that a new value is created each time a field is retrieved, so this value should be simple to construct.
```lua
struct $test:user {
 name = "John Doe",
 gender = "Male",
 age = 18
}
```

To instantiate an instance of a structure, use the `new` syntax. You will then need to set a value for each required field.

To read a field, you just access it using `->`.
```lua
function $test:main() -> void {
  point = new $test:point { x = 10, y = 20 }
  debug.log(point->x) # 10
}
```
> **NOTE** 
> This is technically just a function call under the hood.

You can edit a field by passing a value into the call.
```lua
function $test:main() -> void {
  point = new $test:point { x = 10, y = 20 }
  point->x(30)
  debug.log(point->x) # 30
}
```

You can view the DSL Built-in Functions page for a complete list of primitive types.

# Panicking
Sometimes. your code may be in an invalid state. Something you can do is *panic*.

This will cause that current thread to halt execution, and log an error to all operators in the chat.

## Reading Error Logs
<img width="660" height="167" alt="image" src="https://github.com/user-attachments/assets/f0db6955-f80a-4460-be69-9fbb9f213f35" />

This is an example of a stack trace. It is a bit verbose, let's break it down.
Generally, you will want to read top to bottom.

A stack trace is composed of a series of different lines. This shows you where your code was executing, and where exactly the error occured. In this case, the error occurred because we unwrapped a null instance of a `nullable` value. (Note that we don't know the inner type of `nullable` at runtime, since Java, and consequently Polaris, erases generic types at runtime)

We see further below that this happened at a `player.click_action` event. This event gets called whenever the player submits a dialog. So, we know something happened in our code that handles dialog input submissions. It convientily tells us the file is `akarahnet:auction/submit`, where the error occurred on line 20.
 
