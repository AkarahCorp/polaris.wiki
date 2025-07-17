# Custom Items Overview
Custom Items are the declarative way of adding new items to the server. They can be found in your datapacks, at `/data/<namespace>/engine/item/`.
Custom Items are able to:
- Listen to interactions with the item
- Specify name, stats, and other information
- Be decorated using item templates

# Format
Custom Items are registered using a specific JSON format.
- **Root Object**
  - `model` *Identifier* - A path to a specific item model to use.
  - `name` *String*  - The name of this item.
  - `stats` *Object* - The stats of this item to apply.
    - The keys are the stats to increase.
    - The values are the value to increase the key stat by.
  - `equipment` *Object* - Make this item applicable.
    - `slot` *String* - The slot to be able to put this item in. Must be one of: `head`, `chest`, `legs`, `feet`, `mainhand`, `offhand`.
    - `model` *String* - The armor model to use for this item.
  - `item_template` *Identifier* - The DSL script to use to decorate this item. The script must accept an `event[item.decorate]` parameter.
  - `custom_data` *Object* - Free-form data to associate with this custom item.
  - `events` *Object* - Listeners for events associated with this object. Each value to each key of this object must be a list of DSL scripts.
    - `right_click` - Events to run when a player right clicks using this item. Scripts must accept an `event[item.right_click]` event.
    - `left_click` - Events to run when a player left clicks using this item. Scripts must accept an `event[item.left_click]` event.
    - `menu_click` - Events to run when a player clicks this item in a custom inventory. Scripts must accept an `event[item.menu_click]` event.

