# Config File ⚙️

Tweak how glow sticks behave with a simple, human-readable config. It is great for servers and
single-player alike.

![Config file example - placeholder](./images/config_placeholder.png "Replace with a screenshot that shows the glow_sticks.cfg with a few options visible")

## Where to find it 📁

- Folder: `config/glow_sticks/`
- File: `glow_sticks.cfg`
- The file is created after the mod runs once.

## Options 🔧

- `despawnTicks` (number, default `2`)
    - Controls how often a placed glow stick ages on random ticks.
    - `0` = never age (no despawn)
    - `1` = age every random tick (fast)
    - `2` = 50% chance per random tick
    - `5` = 20% chance per random tick
    - When age reaches 15, the glow stick disappears.
- `spawnRandomParticles` (`true`/`false`, default `true`)
    - Turns random glow particles from placed sticks on or off.
- `randomParticleSpawnRate` (number, default `25`)
    - Higher number = fewer random particles.
- `spawnWaypointParticles` (`true`/`false`, default `true`)
    - Enables the waypoint particles while sneaking with a glow stick in hand.
- `waypointSearchRadius` (number, default `32`)
    - Horizontal search distance in blocks for the waypoint feature.
- `waypointVerticalSearchRadius` (number, default `16`)
    - Up or down search distance in blocks for the waypoint feature.

## Tips 💡

- If your world feels too busy, raise `randomParticleSpawnRate`.
- If you want sticks to last longer, increase `despawnTicks` or set it to `0`.
