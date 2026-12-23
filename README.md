# KaasCore

**A custom Minecraft server plugin developed exclusively for the KaasLandMC Minecraft server.**

KaasCore is a Minecraft Java plugin built using the Bukkit/Spigot API, targeting Minecraft 1.21.5. It provides server-specific functionality, with its primary feature being a custom clan management system.

The project focuses on modularity, maintainability and configurable server functionality, with separate systems for clan management, command handling, configuration management, messaging and player interactions.

# ⭐ Features

## Clan Management System

The core feature of KaasCore is its custom clan management system. Players can:

- Create clans with a custom name and clan type.
- Invite players to join a clan.
- Accept invitations and join existing clans.
- Disband clans.
- Kick members from a clan.
- Leave clans.
- View a list of all existing clans, including their owners and members.
- Automatically persist clan data between server restarts.
- Clan colors based on clan type.
- Player username colors based on clan type.

**Supported clan types:**

| Clan type | Description |
|---|---|
| `HOSTILE` | Hostile clan |
| `NEUTRAL` | Neutral clan |
| `PEACEFUL` | Peaceful clan |

Clan types are also integrated with Minecraft's scoreboard team system, allowing players to be visually grouped and assigned corresponding name colors.

## Nametag Management

Players can toggle the visibility of their nametag using `/hidenametag`.

This functionality is implemented through Minecraft's scoreboard team system. Dedicated teams are created to manage nametag visibility while preserving the player's clan type and associated team color.

## First Time Join Teleport System

KaasCore includes a configurable teleportation system. When enabled, new players joining the server are automatically teleported to a predefined location.

The spawn location and its enabled state can be configured through `config.yml`:

```yml
spawn-location:
  enabled: true
  world: "world"
  x: -2887.5
  y: 162
  z: 359.5
  yaw: 90.0
  pitch: 270.0
```

## Configurable Plugin Messages

Chat messages sent by KaasCore can be customized in `messages.yml`.

Messages support:

- Custom text styling and colors through **MiniMessage**.
- Numbered placeholders for dynamically inserted values.
- Multi-line messages.
- Centralized message management.

This allows server administrators to customize the plugin's messaging without modifying or recompiling the source code.

```yml
general:
  no-permission: "<red>You don't have permission to use this command."

clans:
  created-clan: "<yellow>Successfully created {0} clan, {1}!"
  disbanded-clan: "<yellow>Successfully disbanded clan!"
  cant-leave-own-clan: "<red>You can't leave your own clan. Use /clan disband"
  ...
```
# `</>` Technologies Used

| Technology | Purpose |
|---|---|
| Java | Primary programming language. |
| Maven | Dependency management and project build automation. |
| Bukkit / Spigot API | Minecraft plugin development and server integration. |
| Kyori Adventure | Modern Minecraft text components and messaging. |
| MiniMessage | Configurable message formatting and color support. |
| YAML | Configuration and persistent clan data storage. |
| Lombok | Reducing boilerplate code, including getters. |
| JetBrains Annotations | Nullability annotations and improved code clarity. |


# 📷 Screenshots

The following screenshots demonstrate the clan management system and its command handling.

## Clan listing

![Clan list command result](docs/images/clan-list-command-result.png)

*Displays all clans, their respective clan types, owners and members.*

## Player invitation validation

![Clan invite command target player offline result](docs/images/clan-invite-command-target-player-offline.png)

*Attempting to invite an offline player produces an informative error message explaining that the player must be online to receive an invitation.*

## Command tab completions

![Clan auto command completions](/docs/images/clan-auto-command-completions.png)

*Demonstrates contextual tab completion for clan commands, including available subcommands, online player names and clan types.*

## Clan ownership validation

![Clan leave command as owner reesult](docs/images/clan-leave-command-as-owner-result.png)

*Prevents clan owners from leaving their own clan and informs them that they must disband it instead.*

## Invalid command handling

![Clan command incorrect usage result](docs/images/clan-command-incorrect-usage-result.png)

*Invalid subcommands trigger the command's usage message, displaying the available syntax and options.*

## Clan disband confirmation

![Clan disband command result](docs/images/clan-disband-command-result.png)

*Confirmation message displayed after successfully disbanding a clan.*

## Owner-only command validation

![Clan disband command as member result](docs/images/clan-disband-command-as-member-command-result.png)

*Demonstrates ownership validation for restricted operations such as inviting players, kicking members and disbanding clans.*

## Clan command overview

![Clan command result](docs/images/clan-command-result.png)

*Displays the available clan commands and their respective usage instructions when executing `/clan` without arguments.*

# `>_` Commands


| Command | Description |
|---|---|
| `/clan` | Displays available clan commands. |
| `/clan create <name> <type>` | Creates a clan with the specified name and clan type. |
| `/clan invite <player>` | Invites an online player to your clan. |
| `/clan join` | Accepts a pending clan invitation. |
| `/clan disband` | Disbands your own clan. |
| `/clan kick <player>` | Removes a member from your clan. |
| `/clan leave` | Leaves your current clan. |
| `/clan list` | Lists all existing clans and their members. |
| `/hidenametag` | Toggles your nametag visibility. |
| `/kaascore reload` | Reloads the plugin's configuration and clan data. |

# 🔐 Permissions

| Permission | Description | Default |
|---|---|---|
| `kaascore.clansystem.*` | Grants access to all clan permission nodes. | Disabled |
| `kaascore.clansystem.clan` | Allows access to clan commands. | Everyone |
| `kaascore.clansystem.admin` | Allows administrative clan operations, including changing clan types and disbanding clans. | Operators |
| `kaascore.hidenametag` | Allows players to toggle their nametag visibility. | Everyone |
| `kaascore.reload` | Allows reloading KaasCore. | Operators |

# ⚙️ Configuration

KaasCore separates configuration into multiple YAML files, each managed by its own configuration handler.

## config.yml

Contains general plugin settings, including the first time join teleport system.

```yaml
spawn-location:
  enabled: true
  world: "world"
  x: -2887.5
  y: 162
  z: 359.5
  yaw: 90.0
  pitch: 270.0
```

## clans.yml

Stores persistent clan information. Each clan is identified by its owner's UUID, with its name, type and member UUIDs stored underneath.

```yaml
clans:
  data:
    5bff204a-3e57-4f0d-b0ff-27424931cab9:
      clanName: Tyranids
      clanType: HOSTILE
      clanMembers:
        - 8fc2d435-0d71-4883-aa4c-b2783e6e07e5

    35bd5958-cf7d-4f59-acd9-cd15224d0d11:
      clanName: Teletubbies
      clanType: PEACEFUL
      clanMembers:
        - 48af6a3a-3542-4f54-9492-610a7df5896f
        - 80a13605-86af-4069-815e-291bbdd2e224
```

Clan information is loaded into memory when the plugin starts and persisted through the **ClansConfigHandler**.

The **ClanService** manages the in-memory clan collection, while the **configuration handler** is responsible for reading and writing the actual YAML data.

Invalid clan data encountered during loading is logged and removed from the configuration rather than preventing the entire clan system from loading.

## messages.yml

Contains the plugin's customizable messages. Messages are organized into sections, allowing different systems to access their own messages.

```yaml
general:
  no-permission: "<red>You don't have permission to use this command."

clans:
  created-clan: "<yellow>Successfully created {0} clan, {1}!"
  disbanded-clan: "<yellow>Successfully disbanded clan!"
  cant-leave-own-clan: "<red>You can't leave your own clan. Use /clan disband"
```

### MiniMessage formatting

KaasCore uses **Kyori Adventure's MiniMessage** format to deserialize messages into **Adventure Component** objects. This allows messages to use formatting tags such as:

```yaml
example: "<bold><gold>KaasCore</gold> <yellow>Welcome to the server!</yellow></bold>"
```

Numbered placeholders (`{0}`, `{1}`, etc.) are replaced with runtime values before the message is deserialized. For example:

```java
messageFormatter.getFormattedMessage(
    "clans",
    "created-clan",
    clanType.name,
    clanName
);
```

This keeps message formatting and content separate from the actual command implementation.

# 📂 Architecture

KaasCore uses a modular, service-oriented structure to separate responsibilities between different parts of the plugin. Rather than placing all functionality inside the main plugin class, individual systems are managed by dedicated classes.

## Main plugin class

- `KaasCore.java` serves as the plugin entry point and coordinates initialization and shutdown.
- During `onEnable()`, it initializes the configuration handlers, services, command handlers and event listeners. It also loads persistent clan data and initializes the message formatter.
- During `onDisable()`, the plugin saves clan data and configuration files to ensure changes are persisted.

## Clan system

The clan system is divided into domain classes and a dedicated service layer.

### `Clan` and `ClanType`

Represent the clan domain, including clan ownership, members, names and types.

### `ClanData`

Provides a data representation of a clan for persistence purposes. This separates the stored configuration data from the actual clan object.

### `ClanService`

Contains the main clan management logic. Responsibilities include:

- Creating and removing clans.
- Adding and removing members.
- Looking up clans by owner or member UUID.
- Checking player membership and ownership.
- Loading and saving clan data.

Clans are stored in an in-memory `HashMap<UUID, Clan>`, using the owner's UUID as the key.

The service also returns copies when retrieving individual clans, helping prevent external callers from directly modifying the stored clan objects.

## Annotation based command system

One of the architectural features of KaasCore is its custom annotation based command registration system. Instead of manually registering every command executor and tab completer, command methods can be annotated with `@CommandHandler` and `@CommandCompleter`:

```java
@CommandHandler(
    name = "clan",
    usage = "/clan [create|invite|disband|kick|leave|list]",
    permission = "kaascore.clansystem.clan",
    senderTypes = SenderType.PLAYER
)
private boolean onClanCommand(CommandSender sender, String[] args) {
    // Command implementation
}
```

The command framework uses Java Reflection to discover annotated methods.

During registration, it:

- Finds methods annotated with `@CommandHandler` or `@CommandCompleter`.
- Validates their method signatures.
- Associates them with the corresponding commands declared in `plugin.yml`.
- Registers the executor or tab completer automatically.

When a command is executed, the framework resolves its annotation metadata and checks the sender's permissions and allowed sender types before invoking the appropriate method.

Tab completion follows the same annotation based approach. This reduces repetitive registration code and keeps command metadata close to its implementation.

## Configuration management

Configuration handling follows the **ConfigHandler** interface. Each configuration handler implements three methods:

```java
void setupConfig();
void saveConfig();
void reloadConfig();
```

This provides a consistent structure for managing different configuration files while allowing each handler to implement its own persistence logic. The main plugin class maintains an array of configuration handlers, allowing configuration setup, saving and reloading to be coordinated centrally.

## Message formatting

`MessageFormatter` acts as a centralized messaging utility. It loads messages from `MessagesConfigHandler`, stores processed messages in an in-memory cache and converts them into **Adventure Components** using **MiniMessage**. 

It also supports numbered placeholders, making it possible to dynamically insert player names, clan names and other runtime values without hardcoding complete messages into command implementations.

## Event handling

`EventManager` implements Bukkit's `Listener` interface and centralizes player related event handling. Currently, it handles:
- Teleporting players who joined for the first time to the configured spawn location.
- Restoring players' clan type scoreboard teams when they join the server.

## Scoreboard team management

`ScoreboardTeamManager` centralizes interactions with Minecraft's main scoreboard.

It manages:
- Clan type teams.
- Clan associated player colors.
- Hidden nametag teams.
- Adding and removing players from the appropriate teams.

## 💡 Design Decisions & Implementation

A few implementation choices are particularly relevant to the overall structure of KaasCore.

### UUID-based player identification

Clan ownership and membership are stored using player UUIDs rather than usernames. This ensures that player identification remains consistent even when usernames change.

### Annotation driven commands

Reflection and custom annotations reduce repetitive command registration and centralize command metadata, permissions and sender restrictions.

### Defensive data access

Individual clan lookups return copies of the stored clan objects, reducing the possibility of unintended modifications from outside the service.

### Centralized message formatting

Using a message cache and MiniMessage keeps user-facing text separate from business logic and makes customization easier for server administrators.

# ⚡ Potential Improvements

- **Command framework:** Cache discovered command methods during registration instead of repeatedly scanning methods through reflection during command execution.
- **Clan persistence:** Introduce buffered or batched persistence to reduce repeated YAML file writes when multiple clan changes occur.
- **Thread safety:** Improve the handling of shared in-memory collections if asynchronous operations are introduced.
- **Invitation management:** Improve invitation lifecycle management, expiration handling and support for multiple pending invitations.
- **Configuration validation:** Introduce more comprehensive validation and error handling for malformed configuration values.
- **Testing:** Add automated unit tests for clan management, configuration parsing and command validation.
- **Data persistence:** Consider a database storage implementation if the server's clan system grows significantly.