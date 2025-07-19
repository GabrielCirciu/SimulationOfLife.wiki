The plugin creates a `config.yml` file in the `plugins/SimulationOfLife/` directory. Here's what each section does:

### General Settings

```yaml
general:
  enabled: true                 # Enable or disable the plugin
  debug: true                   # Debug mode for server-side logging
  player-notifications: false   # Send player notifications of their activity
  admin-notifications: true     # Send admin notifications for commands (you shouldn't set this to false :) )
```

### Exhaustion Settings

```yaml
exhaustion:
  place-block: 1.0           # Amount of exhaustion when placing a block (4 points = 1 hunger or saturation)
  mining-block: 1.0          # Amount of exhaustion when destroying a block (4 points = 1 hunger or saturation)
  farming-block: 1.0         # Amount of exhaustion when farming a block (4 points = 1 hunger or saturation)
  hit-entity: 1.0            # Amount of exhaustion when hitting entities (4 points = 1 hunger or saturation)
  default: 1.0               # Amount of exhaustion when doing a default action (4 points = 1 hunger or saturation)
  minimum-food-level: 0.0    # Minimum food level before reducing (prevents starvation if above 1)
  cooldown: 100              # Cooldown between exhaustion in milliseconds (0 = no cooldown)
```

### Specialization Settings

```yaml
specialization:
  mining: 1                 # Amount of points to gain when mining
  farming: 1                # Amount of points to gain when farming
  building: 1               # Amount of points to gain when building
  fighting: 1               # Amount of points to gain when fighting
  athletics: 1              # Amount of points to gain when being athletic
  max-points: 1000          # Maximum points a player can have
  auto-save-interval: 10    # Auto-save interval in minutes (0 = disabled, only save on server shutdown)
```

### Athletics Settings

```yaml
run-speed:
  base-speed: 0.25  # Base run speed when sprinting
  max-speed: 0.9    # Maximum run speed (minecraft max sprint speed is 1.0, going beyond will break it)
```

### Block Exemptions

```yaml
blocks:
  place-exempt:             # Blocks that don't cause exhaustion when placed
    - AIR
    - CAVE_AIR
    - VOID_AIR
  destroy-exempt:           # Blocks that don't cause exhaustion when destroyed
    - AIR
    - CAVE_AIR
    - VOID_AIR
```

### Notification Messages

```yaml
admin-notification-messages:
  prefix: "<dark_gray>[<red>Simulation of Life</red>]</dark_gray> "
  exhaustion-reduced: "<yellow>Exhaustion: <red>{exhaustion}</red>/<green>4</green></yellow>"
  plugin-reloaded: "<green>Plugin configuration reloaded!</green>"
  plugin-status: "<green>Plugin is <dark_green>enabled</dark_green>"
  plugin-disabled: "<red>Plugin is <dark_red>disabled</dark_red></red>" 
```