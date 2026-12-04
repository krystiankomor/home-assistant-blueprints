# Wake-up Light with Sunrise Effect

Brighten a dimmable light over a chosen period. By default, the light rises from 1% to 100% over 30 minutes, starting at 06:20 Monday through Friday and 07:30 on Saturday and Sunday. Requires Home Assistant 2025.8.0 or later and a dimmable light that reports its on/off state. The automation runs without helpers or custom integrations.

## Installation

[![Import blueprint into Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fkrystiankomor%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsunrise_wake_up.yaml)

1. Select the import button, or open **Settings → Automations & scenes → Blueprints → Import Blueprint** and paste the [blueprint URL](https://github.com/krystiankomor/home-assistant-blueprints/blob/main/blueprints/automation/sunrise_wake_up.yaml).
2. Review the blueprint and select **Import blueprint**.
3. Create an automation from the blueprint, choose your light, configure the schedules and save.

## Schedules and brightness

Under **Day groups**, edit the two defaults or add a **Time** trigger for each new group. Set its start time, select the days of the week, and use the trigger menu to rename or remove it. For example, set **Office days** to Monday and Thursday at 06:15, **Work from home** to Tuesday, Wednesday and Friday at 07:30, and **Weekend** to Saturday and Sunday at 09:00.

Each time marks the **start** of a sunrise in Home Assistant's local time zone. For full brightness at 07:00 with a 30-minute sunrise, set the start to 06:30. A group with no weekday restriction runs daily. To skip a group temporarily, disable its trigger from the menu. If two groups start at the same time, only one sunrise runs. An active run, including a pause, snooze or shutoff countdown, ignores additional starts.

## Brightness curves

The curve controls how quickly the light brightens between its initial and final settings. The chart uses a 30-minute sunrise from 1% to 100%, with updates every 10 seconds.

![Light brightness over 30 minutes. The custom 0.5 curve brightens fastest at first, followed by linear, quadratic and cubic. All four finish at 100%.](brightness-curves.png)

| Curve | Brightness after 15 min | How it feels |
| --- | ---: | --- |
| Linear | 50% | Brightness increases in equal increments. |
| Quadratic (default) | 26% | A gentle start, with most of the brightening in the second half. |
| Cubic | 13% | Stays dim longer than quadratic, then brightens more steeply near the end. |
| Custom (0.5 shown) | 71% | Brightens quickly at first, then more gradually. |

For **Custom**, an exponent of 1 gives the linear curve, 2 gives quadratic and 3 gives cubic. Choose a value between 0 and 1 for a faster start, or above 1 for a slower start. For example, the default custom exponent of 1.5 falls between linear and quadratic.

### Color temperature

Enable **Adjust color temperature during wake-up** to change the white tone together with brightness. Choose the initial and final temperatures in kelvin. The defaults are 2700 K (warm white) and 5000 K (cooler white). You can reverse them for a warmer finish or use the same value to hold one white tone throughout.

Both settings follow the same curve and update interval. With the default quadratic curve, halfway through the routine both have covered 25% of their range. For a lamp supporting 2700–5000 K, that means 3275 K at the halfway point. Pausing or snoozing resumes both from the same step. The blueprint limits the endpoints to the range reported by your light. Lights without a color temperature mode receive brightness updates only.

### Brightness update interval (advanced)

The default 10-second interval works well for most wake-up routines. If the light brightens in noticeable jumps, try a shorter interval.

The interval sets how often the blueprint sends a brightness command. Each command uses a whole percentage. For a linear fade from 10% to 20% over 10 minutes, brightness rises by one percentage point per minute.

| Update interval | What the lamp receives |
| --- | --- |
| 10 seconds (default) | Six commands per minute. Several consecutive commands send the same rounded brightness. |
| 1 minute | Each whole percentage in order, from 10% through 20%. |
| 2 minutes | 10%, 12%, 14%, 16%, 18%, then 20%. The larger jumps can be more noticeable. |

With a quadratic or cubic curve, levels can repeat near the start and jump by several points near the end, even with the same interval. The last update always applies the final brightness.

## Manual light control

Choose what happens when Home Assistant sees the light switch off during the sunrise. An off command from another automation has the same effect as using the switch.

| Mode | What happens |
| --- | --- |
| Cancel | End the sunrise and leave the light off. |
| Continue | Immediately turn the light back on and continue from the current brightness step. |
| Pause | Wait for the light to turn on, restore the current step and resume the timer. |
| Snooze | Wait for the configured snooze duration (5 minutes by default), then restore the current step and resume the timer. |

Brightness adjustments while the light stays on last until the next scheduled update.

## After your wake-up routine

Use **Light after your wake-up routine** to choose what happens once the lamp reaches its final brightness.

| Option | Result |
| --- | --- |
| Leave the light on | Keep the final brightness until someone or another automation changes it. |
| Turn off | Choose how long the light stays on after your wake-up routine. At 0 minutes (the default), it turns off right away. Switching it off during the countdown cancels the timer. |

By default, the light stays on after your wake-up routine.

## Actions before and after your wake-up routine

Both action lists are optional and work with either light setting.

- **Actions before your wake-up routine** run once at the scheduled start. For example, start a playlist. The light starts brightening when these actions finish.
- **Actions after your wake-up routine** run once after the light reaches its final brightness and any shutoff delay ends. For example, open the blinds. Switching off the light during the countdown ends the delay early and runs these actions.

Cancelling the wake-up during brightening skips the after actions. Pausing or snoozing resumes the same routine without repeating the before actions.

## Updates

In **Settings → Automations & scenes → Blueprints**, open the blueprint menu and select **Re-import blueprint** to apply an update.
