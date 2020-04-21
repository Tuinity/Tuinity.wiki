# tuinity.yml
### To quickly find an option here simply ctrl-f its key from the config.

## Global settings

### config-version-please-do-not-modify-me
Don't touch this.

### target-chunk-sends-per-player-per-second
#### Default: 40.0

The target rate to send chunks at for each player. So by default each player is targeted to receive 40 chunks per second.

For servers with high playercounts, or players with bad networking, it's recommended to lower this value.

### delay-chunkunloads-by
#### Default: 1

Delays chunk unloads by the specified time (in seconds).

## Per world settings

### Config keys are generated only for the default world settings (world-settings.default). World specific sections are generated, but are left empty - if you want to override the setting for a specific world, copy the setting from the default settings to the specific world section.

### no-tick-view-distance
#### Default: -1

A view distance where chunks load and send to the client, but they and the entities in them do not tick. -1 will default to world view distance.
Regular server view distance can be configured per world via spigot.yml.

A no-tick view distance of 15 with a regular view distance of 10 would mean 10 chunks away from the player can tick, and then the remaining 5 will not.

### lag-compensate-block-breaking
#### Default: true

Option to determine whether block breaking is impacted by TPS. In vanilla, block breaking is determined by server TPS - if the TPS is lower, then block breaking takes longer. However, the client thinks block breaking proceeds at 20tps, so this can cause disagreements with the server on whether a block was broken or not. Lag compensation fixes this by moving the server's checks to use time rather than ticks.

### spawn-limits

Identical to bukkit.yml except these are per world. All values default to -1, indicating that bukkit.yml's values should be used.

### max-pending-chunk-loads
#### Default: 1

Determines the maximum number of chunks that all players can have to be loading. This value affects all chunks players want to load. Effectively, this determines the maximum number of chunks a world can have to be loading for players.