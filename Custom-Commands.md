Polaris allows you to create custom commands.

## Format
Commands are created in the JSON format. They are placed in `data/<namespace>/engine/command/<command name>.json`.
Note that these commands are _not_ namespaced to the player, try to avoid duplicating commands name. If you're making a library, consider making a single command to put your subcommands under.

## Nodes
Commands are comprised of _command nodes_.

Minecraft: Java Edition uses a system called Brigadier to manage commands. This represents commands as a tree of nodes.

For example, you may know the say command. `/say` sends whatever you type into the chat. e.g `/say hello` outputs `hello`.

<img width="400" height="864" alt="image" src="https://github.com/user-attachments/assets/d4235eb9-4e97-400f-a52b-1d65f291e040" />

This tree represents how Brigadier sees the command.