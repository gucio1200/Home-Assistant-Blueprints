# Motion-activated Light Blueprint for Home Assistant

This repository contains a Home Assistant automation blueprint that provides advanced motion-activated lighting control with multiple conditions and customization options.

https://github.com/iainsmacleod/Home-Assistant-Blueprints

If you like this blueprint and want to support me, feel free to leave a donation.

<a href="https://www.buymeacoffee.com/iainmacleod" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-blue.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>

## Features

- Control lights based on motion detection from one or more sensors
- **Three operating modes**: Simple Turn On, RGB Color Control, or Color Temperature Control
- **RGB Color Picker**: Visual color wheel interface for selecting custom colors (improvements by [@smithad150](https://github.com/smithad150/))
- **Color Temperature Control**: Slider-based Kelvin temperature selection (improvements by [@smithad150](https://github.com/smithad150/))
- Configurable brightness levels (0-255)
- Conditional activation based on the state of another entity
- Blocking functionality to prevent activation in certain scenarios
- Configurable wait time after motion stops
- Leaves lights switched on by hand alone until they are switched off again, also after a Home Assistant restart
- Support for both light and switch entities

## Installation

Requires Home Assistant 2026.12 or newer.

You can add this blueprint to your Home Assistant instance by:

1. Going to **Settings** > **Automations & Scenes** > **Blueprints**
2. Click the **Import Blueprint** button
3. Paste the URL of this repository and click **Preview**
4. Click **Import Blueprint**

## Configuration Options

### Required Settings

- **Motion Sensors**: one or more sensors that turn the lights on and keep them on while they report presence. Any binary sensor counts while it is on (groups and template helpers without a device class too); a media player counts while it is on, playing, paused or buffering, e.g. a receiver that keeps a lamp lit while it plays; an input boolean while it is on.
- **Lights**: One or more lights to be controlled by the automation
- **Wait Time**: Duration to keep lights on after motion stops (default: 120 seconds). Set to **0** to disable automatic turn-off — the automation will only turn lights on; you turn them off manually or with another automation.

### Optional Settings

- **Mode**: Select how the light should be controlled:
  - **Turn On**: Simple on/off control with optional brightness
  - **RGB**: Full color control with visual color picker and brightness
  - **Temperature**: Color temperature control (Kelvin) with brightness
- **Brightness**: Light brightness level (0-255). Leave empty to keep the light's current brightness.
- **Color**: RGB color selection using visual color picker (only used in RGB mode, default: white [255, 255, 255])
- **Color Temperature**: Kelvin temperature selection via slider (only used in Temperature mode, default: 4000K, range: 2700-6500K)
- **Hold Sensors**: sensors that keep the lights on while they report presence but never turn them on, e.g. the hall sensors for a stairs light. Same entity types as the motion sensors, plus lights and switches, which count while they are on, e.g. the other lamp of a pair.
- **Activation Entities** (formerly Door Sensors): entities that turn the lights on the moment they change to the **Activation State**, ahead of the motion sensors and regardless of the blocking entity (the condition entity and the light level still apply): door contacts opening (state `on`), whether someone is arriving or leaving, or e.g. a TV switch turning off (state `off`). They do not keep the lights on.
- **Activation State** (default: `on`): the state the activation entities change to.
- **Activation Hold Time** (default: 0): seconds the lights stay on after an activation even when nobody is detected, also when the lights were already on, e.g. 120 to light the room for a while after the TV is switched off. An activation while the lights are kept off by Relight Mode turns them on again.
- **Turn Off Lights Left On** (default: off): also turn the lights off, after the Wait Time, when they are on while no sensor reports presence, even if the automation did not turn them on. Catches lamps that come back on after a power cut. A lamp switched on in an app, by voice or with a remote is still left on (see the next option), but one switched on at its own wall switch looks the same as after a power cut and goes off. Lamps switched on by another automation are left alone, and so is everything while the blocking entity blocks (unless the blocking entity is one of the lights).
- **Lights Switched On By Hand** (default: Leave on): what happens to lights that somebody switched on in an app, on a dashboard, by voice, with a remote or at the wall switch:
  - **Leave on** – the automation does not touch the lights until all of them are off again, whoever comes and goes. Then it works as usual.
  - **Leave on, also after dimming by hand** – the same once somebody dims or recolors lights that this automation turned on, in an app or with a remote (a remote that Home Assistant shows as an event entity).
  - **Turn off** – they go off after the Wait Time like the others.

  Lights switched on by another automation are left on as well, until an activation entity fires. With **Turn Off Lights Left On** the automation takes those over on the next motion instead. A lamp that comes back from `unavailable` was not switched on by hand.

### Conditional Controls

- **Condition Entity**: optional entity whose state is checked before the lights turn on. Turning them off, and the countdown after a restart or reload, are not gated by it.
- **Allowed States**: Comma-separated list of states for the condition entity
- **Light Level Threshold** (default: 0 = off, in lx): lights turn on only while the room is darker than this, and they also turn on when the room gets this dark while a motion sensor reports presence (someone sitting in the room at dusk). The room level is the average of the **Illuminance Sensors** or, when none are given, of the device illuminance sensors (entity ID containing `illuminance` or `lux`) in the automation's area, or in the lights' areas when the automation has no area, so a new sensor in the room is picked up on its own. Readings older than 24 hours are skipped, and without any reading the light level does not block. Lights that are already on are taken over regardless of the level. Within a minute after the lights went off the room still counts as dark for motion (sensors lag behind the lamp), and the dark trigger waits that minute, so switching a light off by hand does not bring it straight back.
- **Illuminance Sensors** (optional): sensors to average instead of the automatic ones.
- **Blocking Entity**: Entity that can prevent the automation from running
- **Blocking States**: States of the blocking entity that will prevent activation
- **Blocking Minimum Duration** (default: 0): the blocking entity only blocks once it has been in a blocking state for this many seconds. Use a few seconds when two automations share a sensor and block each other's lights, so a light that the same motion switched on a moment earlier does not block this one.
- **Resume When Allowed** (default: off): when the blocking entity leaves its blocking states, or the condition entity changes to an allowed state, while a motion sensor still reports presence, the lights turn on at once instead of at the next motion (not within a minute after they went off, and the light level still applies). Example: an outdoor light with `binary_sensor` night as the condition entity turns on when it gets dark while someone is outside. A light switched off while the blocking entity is blocking ends the run, so the automation does not wait for the room to clear first.
- **Relight Mode** (default: Immediately): what happens when a light is turned off (manually or by another automation) while any sensor still reports presence:
  - **Immediately** – turn it back on right away.
  - **After room clears** – keep it off until every sensor has been clear once, then react to motion normally. Good for stairs, "all off" buttons or TV scenes.
  - **Never** – leave it off.
- **Transition**: optional fade time for turning lights on and off.

## How It Works

1. When motion is detected, an activation entity changes to its Activation State (e.g. a door opens), or the room gets darker than the Light Level Threshold while someone is present, the blueprint checks all configured conditions (entity states, light level, blocking entities; activations skip the blocking entity)
2. If conditions are met, lights turn on based on the selected mode:
   - **Turn On mode**: Lights turn on with optional brightness setting
   - **RGB mode**: Lights turn on with selected color and brightness
   - **Temperature mode**: Lights turn on with selected color temperature and brightness
3. When **all** motion and hold sensors report no motion, if **Wait Time** is greater than 0, the blueprint waits for the configured time period, then turns the lights off. Any sensor detecting motion during that period restarts the countdown, even while a blocking entity prevents a new run.
4. Reloading an automation (editing it, re-importing the blueprint) or restarting Home Assistant cancels a running countdown. The blueprint listens for Home Assistant start and `automation_reloaded` and, for the automations that were actually reloaded, restarts the countdown for lights that are still on, without turning anything on and without checking the blocking entity or the condition entity. Right after a Home Assistant start, lights from integrations that publish their state late (e.g. Zigbee lights before Zigbee2MQTT republishes them) are still `unknown`/`unavailable`; the blueprint waits up to 3 minutes for their real state and then restarts the countdown only if something is actually on. Motion ends that wait early and is handled like a normal motion trigger (the motion trigger itself is ignored while the resume run is waiting). If **Wait Time** is 0, the turn-off sequence is skipped and lights stay on until turned off by another automation or manually.
5. The lights count as switched off only when none of the targets is on. One lamp switched off by hand, or one that did not come on, does not stop the countdown for the others, and Relight Mode applies only when every target is off. Service calls use `continue_on_error`; when no light comes on within 15 seconds the run ends and the next motion tries again. A turn-off is checked after 10 seconds (plus the transition) and sent once more to the lights that stayed on since then; motion within that time turns the lights back on.
6. Who switched a light on is read from the context of its off-to-on change: a user, a remote (an event entity), another automation, a command without a user (e.g. a voice satellite), or the device itself (its wall switch). The automation's own commands do not count, also when the lamp answers late or when somebody taps again while the automation is turning the light back on. Pressing "on" for a light that is already on changes nothing, so it does not count either. Home Assistant forgets who it was when it restarts, so after a restart or a reload the blueprint looks at the history (12 hours, or up to 3 days back to the automation's last run): lights that started a run of this automation the moment they came on, or that were on in an empty room for 15 minutes longer than the Wait Time, were switched on by hand. The time Home Assistant was away does not count as an empty room. For the same reason a run for lights switched on by hand first saves Home Assistant's states (`homeassistant.save_persistent_states`), so they are recognized after a crash too. This needs the recorder; without the history the lights get the countdown as before. Lights dimmed by hand are recognized after a restart only by the empty room.

## Advanced Functionality

The blueprint includes several advanced features:

- **One run at a time** - One run owns the lights from turn-on to turn-off; it tracks motion, manual switch-off and relighting itself, so new triggers while it runs are ignored and the countdown is never reset by unrelated events. Only lights switched on by hand end it (`mode: restart`) and start a run that waits until they are off
- **Lights and Switches** can be entities, areas, devices, labels or floors; areas/devices/labels/floors contribute their non-hidden light entities, switches must be listed as entities
- **Multiple Condition Checks** - Evaluates entity states, light level and blocking conditions
- **Template Conditions** - Uses templating for flexible condition evaluation
- **Multiple Operating Modes** - Choose between simple on/off, RGB color control, or color temperature control
- **Visual Color Selection** - RGB color picker with color wheel interface
- **Flexible Entity Support** - Works with both light and switch entities

## Example Use Cases

- **Hallway Lighting**: Turn on hallway lights when motion is detected, but only at night (using Temperature mode for warm white)
- **Bathroom Lights**: Activate with custom brightness and color temperature based on time of day
- **Kitchen Under-cabinet Lighting**: Turn on when motion is detected but only if the main kitchen light is off (using RGB mode for accent colors)
- **Outdoor Pathway Lights**: Activate only at night (a night binary sensor as the condition entity, with Resume When Allowed so the lights also come on when night starts while someone is outside)
- **Bedroom Night Light**: Use Temperature mode with warm color temperature (2700-3000K) for night-time motion activation
- **Workshop Lighting**: Use RGB mode to set bright white or specific colors for task lighting

## Credits

Special thanks to [@smithad150](https://github.com/smithad150/) for improvements to the RGB color picker and color temperature selection functionality.

## Troubleshooting

If your automation isn't working as expected:

- **Wait Time 0**: A wait time of 0 means the automation never turns the lights off (on-only mode). If you want “turn off as soon as motion clears”, set wait time to 1 second or your sensor’s clear delay instead.
- Check that your motion sensors are correctly reporting motion
- Verify that any conditional entities have the expected states
- Check that blocking entities aren't preventing activation
- Verify that the selected mode (Turn On, RGB, or Temperature) matches your light's capabilities
- For RGB mode, ensure your lights support color changes
- For Temperature mode, ensure your lights support color temperature adjustments
---

# Air Purifier PM2.5 Curve Blueprint

`air_purifier_pm25_curve.yaml` drives an air purifier from one or more PM2.5 sensors through an editable curve.

## Configuration Options

- **PM2.5 Sensors**: one or more sensors; unavailable or non-numeric ones are skipped.
- **Combine Sensors**: Mean, Max, Median or Min of the readings, rounded up.
- **Curve Points**: comma-separated `PM:percent` points, e.g. `10:15, 44:100` (equal to `percent = (PM - 4) x 2.5` between 10 and 44). Values between points are interpolated linearly; above the last point the last level is kept.
- **Below The First Point**: Auto preset, Turn off, or Keep the first point's level.
- **Level Control**:
  - **Fan percentage**: standard `fan.set_percentage`.
  - **Xiaomi MIoT favorite level**: selects the manual preset and sets the favorite level with `xiaomi_miot.set_property` (finer than purifiers whose percentage has only a few speeds). The level is `percent / 100 x Max Favorite Level`, at least 1.
- **Window Sensor / Window Dependency Switch** (optional): the purifier turns off while the window sensor is on; with a dependency switch set, only while that switch is on as well.

The automation only sends a command when the preset, level or percentage actually changes.
