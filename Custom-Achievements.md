Currently, Vanilla advancements can be difficult to learn and work with. So, Polaris has designed it's own abstraction that plays nicer with the DSL.

Custom advancements have all of their information in the `data/<namespace>/engine/achievement` directory.

## Achievement Kinds
You can define a kind of achievement in the `data/<namespace>/engine/achievement/kind` folder.

They generally follow this format.
```json
{
    "name": "Something's fishy...",
    "description": "Catch 1 fish.",
    "custom_data": {
        "points": 5
    },
    "triggers": [
        "polaris:player.tick"
    ],
    "criteria": {
        "akarahnet:match_player_stat": {
            "id": "fish_caught",
            "min": 1
        }
    }
}
```

This is an example of an achievement from akarahnet.

The `name` field corresponds to the name of the achievement, and the `description` corresponds to the description.

`custom_data` is any runtime value in JSON format, you will be able to call the `achievement::custom_data` method to obtain this value.

`triggers` represent what set of events to listen for. 

A few events come pre-made:
- `polaris:player.tick` The criteria for this advancement is checked whenever the server ticks.

## Triggers
This is similar to the `event` system in the DSL, but you can register your own events. This will eventually be refactored into the event system itself.

You can define triggers in the `data/<namespace>/engine/achievement/trigger/` folder. For now, you should just provide an empty object `{}` JSON. Instead, you will write DSL code that activates the trigger.

## Criteria
You may want to check if a player matches certain conditions before awarding an achievement. This allows you to do that. Some criteria come built-in:
- `polaris:has_item` - Checks if the player's inventory contains an item of a certain ID and minimum amount of it
- `polaris:any_of` - Takes a list of criteria objects, and returns true if any of the conditions inside are true
- `polaris:all_of` - Takes a list of criteria objects, and returns true if all of the conditions inside are true

You can define criteria in the `data/<namespace>/engine/achievement/criteria` folder. You will provide a JSON object with a `function` key that has the ID of the corresponding function to evaluate the criteria.
```json
{
    "function": "akarahnet:achievement/check_criteria/match_player_stat"
}
```

This function will be called with certain values:
```lua
function $akarahnet:achievement/check_criteria/match_player_stat(player: entity, flags: dict[string, any]) -> boolean {
    # ...
}
``` 

## Listening to Achievements
You can detect to when a custom achievement is awarded using the `player.complete_achievement` event, which accepts a `player` parameter and an `identifier` parameter, with the ID of the achievement. 