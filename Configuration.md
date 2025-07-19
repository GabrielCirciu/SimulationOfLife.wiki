## Configuration

The plugin creates a `config.yml` file in the `plugins/SimulationOfLife/` directory. Here's what each section does:

### General Settings

```yaml
general:
  enabled: true             # Enable or disable the plugin
  debug: false              # Debug mode for server-side logging
  player-messages: false    # Send player messages of their activity
  admin-messages: true      # Send admin messages for commands (you shouldn't set this to false :) )
```

### Exhaustion Settings

```yaml
exhaustion:
  place-block: 1.0          # Amount of exhaustion to gain when placing a block (0.0 - 20.0)
  mining-block: 1.0         # Amount of exhaustion to gain when destroying a block (0.0 - 20.0)
  farming-block: 1.0        # Amount of exhaustion to gain when farming a block (0.0 - 20.0)
  hit-entity: 1.0           # Amount of exhaustion to gain when hitting entities (0.0 - 20.0)
  default: 1.0              # Amount of exhaustion to reduce when doing a default action (0.0 - 20.0)
  minimum-food-level: 0.0   # Minimum food level before reduction happens (prevents starvation at >0)
  cooldown: 100             # Cooldown between exhaustions in milliseconds (0 = no cooldown)
```

### Specialization Settings

```yaml
specialization:
  building: 1               # Amount of points to gain when building
  fighting: 1               # Amount of points to gain when fighting
  athletics: 1              # Amount of points to gain when being athletic
  mining: 1                 # Amount of points to gain when mining
  farming: 1                # Amount of points to gain when farming
  max-points: 100           # Maximum points a player can have
```

### Athletics Settings

```yaml
run-speed:
  base-speed: 0.2           # Base run speed when sprinting (default Minecraft sprint speed is ~0.2)
  speed-increase-per-level: 0.005  # Speed increase per athletics level (0.01 = 1% increase per level)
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

### Messages

```yaml
messages:
  prefix: "<dark_gray>[<red>Simulation of Life</red>]</dark_gray> "
  exhaustion-reduced: "<yellow>Exhaustion: <red>{exhaustion}</red>/<green>4</green></yellow>"
  plugin-reloaded: "<green>Plugin configuration reloaded!</green>"
  plugin-status: "<green>Plugin is <dark_green>enabled</dark_green>"
  plugin-disabled: "<red>Plugin is <dark_red>disabled</dark_red></red>" 
```