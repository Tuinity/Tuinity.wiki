# tuinity.yml
### To quickly find an option here simply ctrl-f its key from the config.

## Global settings

### config-version-please-do-not-modify-me
Don't touch this.

### delay-chunkunloads-by
#### Default: 5

Delays chunk unloads by the specified time (in seconds).

### lag-compensate-block-breaking
#### Default: true

Option to determine whether block breaking is impacted by TPS. In vanilla, block breaking is determined by server TPS - if the TPS is lower, then block breaking takes longer. However, the client thinks block breaking proceeds at 20tps, so this can cause disagreements with the server on whether a block was broken or not. Lag compensation fixes this by moving the server's checks to use time rather than ticks.

### packet-limiter
#### Default:
```
packet-limiter:
  kick-message: '&cSent too many packets'
  limits:
    all:
      interval: 7.0
      max-packet-rate: 500.0
    PacketPlayInAutoRecipe:
      interval: 4.0
      max-packet-rate: 5.0
      action: DROP
```

The `all` section refers to all incoming packets. This section cannot have
an `action` defined, it is always set to kick the player when the limit is violated.
If `interval` or `max-packet-rate` is less-than 0, the limit is disabled.

Specific packet limits have the section name as the packet's name. These can be obtained from timings.
Each specific limit can be set with an action to DROP packets above the limit or to KICK the player. 
If the action setting is missing, then it defaults to KICK. 
If `interval` or `max-packet-rate` is less-than 0, the limit is disabled.

PacketPlayInAutoRecipe is in the default config due to how expensive the packet handling is for this packet - this config option effectively patches the auto recipe server crash exploit.

### use-new-light-engine
#### Default: true

Option to use the [Starlight](https://github.com/Spottedleaf/Starlight) light engine. 
Disabling it can be useful for debugging purposes or for compatibility with some plugins that might expect the Vanilla light engine.

### send-full-pos-for-hard-colliding-entities
#### Default: true

Some collisions, namely those with Boats and Minecarts, are subject to client/server desync. For example, sometimes while standing on a boat the player will be constantly teleported around. A lot of these problems can be solved by sending the precise entity location to clients, which is what this option does when enabled. There can be some rare cases where the bandwidth tradeoff is not worth it, so only then should you set this to false.

## Per world settings

### Config keys are generated only for the default world settings (world-settings.default). World specific sections are generated, but are left empty - if you want to override the setting for a specific world, copy the setting from the default settings to the specific world section.

### spawn-limits

Identical to bukkit.yml except these are per world. All values default to -1, indicating that bukkit.yml's values should be used.