# Waypoint Feature 🧭

Use guiding particles to find the next glow stick of the same color. It is fast, simple, and
client-only.

![Waypoint particles showing direction - placeholder](./images/waypoint_placeholder.png "Replace with a screenshot that shows waypoint particles leading to the next glow stick of the same color")

## How it works

- Hold a glow stick in your hand.
- Sneak (hold Shift).
- Small particles will draw a path to the nearest placed glow stick of the same color.
- The color must match the stick in your hand.
- It runs on the client only, so the server stays light.

## Settings ⚙️

You can change these in the config file:

- `spawnWaypointParticles`: turn the feature on/off (default: true)
- `waypointSearchRadius`: how far to search horizontally in blocks (default: 32)
- `waypointVerticalSearchRadius`: how far to search up/down in blocks (default: 16)

## Tips 💬

- Use the same color for a full path.
- Great for caves, long tunnels, and getting back to your base.
