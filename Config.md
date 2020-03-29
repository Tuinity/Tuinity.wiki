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
#### Default: 10

Delays chunk unloads by the specified time (in seconds).

## Per world settings

### Config keys are generated only for the default world settings (world-settings.default). World specific sections are generated, but are left empty - if you want to override the setting for a specific world, copy the setting from the default settings to the specific world section.

### no-tick-view-distance
#### Default: -1

A view distance where chunks load and send to the client, but they and the entities in them do not tick. -1 will default to world view distance.
Regular server view distance can be configured per world via spigot.yml.

A no-tick view distance of 15 with a regular view distance of 10 would mean 10 chunks away from the player can tick, and then the remaining 5 will not.

### optimized-tracker
#### Default: true

Enables an optimised tracking method for determining which entities to send to players. The ranges are by chunk rather than block range. This option is incompatible with plugins like EntityTrackerFixer but also removes the need for them entirely.

Players and the ender dragon are exempt from this optimisation.
### optimized-tracker-track-range
#### Default: -1

The range in a square radius (like view distance, in chunks) where entities are sent to the player. After an entity is sent to the player it is updated until it leaves the untrack range. -1 means the value is configured automatically from spigot.yml (exactly the same value picked for untrack range).

### optimized-tracker-untrack-range
#### Default: -1

Once a tracked entity leaves this range (square radius like view distance, in chunks) it is removed from view from the player. -1 means this value is configured to the highest tracker range (converted to chunk range) from spigot.yml.