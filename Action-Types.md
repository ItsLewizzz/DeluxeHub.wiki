# Action Types

These are used in the configuration file (config.yml) that allow you to run different types of actions. You can use the `%player%` placeholder to replace with said player name.

You can find the list below:
### Player Message
* **Action Syntax:** `[message] <message>`
* **Description:** This sends a message to the player.
* **Example:** `[message] Hello %player%! Welcome to this server!`

### Player Command
* **Action Syntax:** `[command] <command>`
* **Description:** This executes a command as the player.
* **Example:** `[command] warp spawn`

### Console Command
* **Action Syntax:** `[consolecommand] <command>`
* **Description:** This executes a command as console.
* **Example:** `[consolecommand] give %player% diamond_shovel 1`

### Player Title
* **Action Syntax:** `[title] <title;subtitle;fadein;stay;fadeout>`
* **Description:** This send a title message to the player.
* **Example:** `[title] <Welcome %player%;to ExampleMC!;3;5;3`

### Player Sound
* **Action Syntax:** `[sound] <sound>`
* **Description:** This send a sound to the player.
* **Example:** `[sound] ENTITY_LEVEL_UP`

### Player Gamemode
* **Action Syntax:** `[gamemode] <gamemode>`
* **Description:** This sets a player's gamemode.
* **Example:** `[gamemode] CREATIVE`

### BungeeCord
* **Action Syntax:** `[bungee] <server>`
* **Description:** This sends a player to a specified BungeeCord server.
* **Example:** `[bungee] factions`