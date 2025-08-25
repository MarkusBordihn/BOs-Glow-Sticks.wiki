# Redstone Support 🔴

Use redstone to control glow sticks: turn them off, lock their brightness, or sync many at once.

![Lever toggling a glow stick - placeholder](./images/redstone_lever_placeholder.png "Replace with a screenshot that shows a lever next to a glow stick and the light turning on/off")

## Basics

- A glow stick becomes redstone-controlled if any neighbor emits or carries a signal (lever, torch,
  wire, repeater, etc.).
- When controlled:
    - `POWERED` = true if signal > 0, false if signal = 0.
    - `AGE` is set to `15 - signal`.
    - If `POWERED` is false (signal = 0), light turns off.
    - If `POWERED` is true, stronger signal = brighter light.
- While controlled, natural aging and despawn is paused.
- Glow sticks do not output power (signal = 0), but internally count as a signal source to keep
  neighbor updates consistent.

## Examples 🧪

- Lever toggle: Place a lever next to a glow stick.
    - Lever off (0 power): the glow stick is controlled but dark.
    - Lever on (15 power): the glow stick is bright and won't age.
- Redstone torch: Place a torch next to it to keep max brightness (age = 0).
- Repeater line: Run dust and repeaters past several glow sticks to sync their brightness.

![Repeater line controlling multiple glow sticks - placeholder](./images/redstone_line_placeholder.png "Replace with a screenshot that shows a repeater line controlling brightness of multiple glow sticks")

## Tips 💡

- Use redstone control for bases or builds where you want permanent light without natural fade.
- Remove the redstone to return the glow stick to normal behavior (aging resumes).
