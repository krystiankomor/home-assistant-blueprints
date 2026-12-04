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

Choose the initial and final brightness, duration and update interval. Linear adds equal brightness increments. Quadratic and cubic start slowly and brighten faster near the end. Custom raises the elapsed fraction of the sunrise to your chosen exponent. Values below 1 brighten faster at the start. The last update applies the exact final setting even when the interval does not divide the duration evenly.

## Manual light control

Choose what happens when Home Assistant sees the light switch off during the sunrise. An off command from another automation has the same effect as using the switch.

| Mode | What happens |
| --- | --- |
| Cancel | End the sunrise and leave the light off. |
| Continue | Immediately turn the light back on and continue from the current brightness step. |
| Pause | Wait for the light to turn on, restore the current step and resume the timer. |
| Snooze | Wait for the configured snooze duration, then restore the current step and resume the timer. |

Brightness adjustments while the light stays on last until the next scheduled update. Set **Time at final brightness** to turn the light off after the sunrise. Zero leaves it on. Switching the light off during the countdown ends that run.

## Updates

In **Settings → Automations & scenes → Blueprints**, open the blueprint menu and select **Re-import blueprint** to apply an update.

When upgrading from the version with separate weekday and weekend inputs, note your chosen times and days before re-importing. Open each existing automation, enter those settings under **Day groups** and save. This version uses the two default groups until you configure your own.
