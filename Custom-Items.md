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
  - `components` *Object* - Various fields that are applicable to an item.
    - `equippable` *Object* - Make this item applicable.
      - `slot` *String* - The slot to be able to put this item in. Must be one of: `head`, `chest`, `legs`, `feet`, `mainhand`, `offhand`.
      - `asset_id` *String* - The armor model to use for this item.
    - `places_block` *Identifier* - The vanilla item to use to represent this custom item. *This field will later be changed when data-driven items arrive in Vanilla.*
    - `max_stack_size` *Integer (1-99)* - The maximum stack size that this custom item will allow.
    - `color` *Integer* - The dyed color of this item. To perform a conversion, create a Hexadecimal RGB color code, and turn it into a decimal number. Do the inverse to get the HEX out of this field.
    - `trim` *Object* - The armor trim this item has.
      - `material` *Identifier* - The material to use for this trim. Vanilla fields are: `amethyst`, `copper`, `diamond`, `emerald`, `gold`, `iron`, `lapis`, `quartz`, `netherite`, `redstone`, and `resin`.
      - `asset_id` *Identifier* - The armor trim type to apply.
      - `player_skin` *Integer Array* - If this item is a player head, you can apply the skin of a player's UUID. This parameter accepts a 4-length array of integers. These integers should correspond to each 32 bits of the UUID. *This format will be improved later*. 
  - `custom_data` *Object* - Free-form data to associate with this custom item.
  - `item_template` *Identifier* - The DSL script to use to decorate this item. The script must accept an `event[item.decorate]` parameter.

