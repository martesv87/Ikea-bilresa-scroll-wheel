# IKEA BILRESA Scroll Wheel – 3 Channels

[![Add to Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmartesv87%2FIkea-bilresa-scroll-wheel%2Fblob%2Fmain%2Fikea_bilresa_scroll.yaml)

A Home Assistant automation blueprint for the IKEA BILRESA scroll-wheel remote connected via Matter. One automation controls all three channels and nine event entities.

## Features

- Choose the BILRESA Matter device once; the nine numbered button event entities are assigned automatically.
- Select one or more dimmable lights per channel, without creating a light group. Lights are optional per channel: configure only the channels you use.
- Rotate right to brighten lights that are on; lights that are off turn on at their previous brightness.
- Rotate left to dim only the lights that are on.
- Press the wheel once to toggle all selected lights together: if any are on, turn all off; otherwise turn all on.
- Configure a separate double-press action and long-press action for each channel. Actions can run scenes, scripts, media controls, light controls, or any other Home Assistant action.
- The additional press actions are optional and do nothing until configured. Long-press actions fire at the start of the hold; release events are ignored.
- Configurable dimming increment (default: 5% per reported scroll step).
- Turning on a light does not specify a new brightness, so compatible lights resume their previous brightness.
- The original dimming behavior is retained: left-scroll events containing 8 or more steps are ignored; rotating left while off does not turn a light on.

## Requirements

- Home Assistant 2024.10 or later (minimum syntax version).
- IKEA BILRESA scroll-wheel remote added through Matter, exposing nine enabled button event entities with consistent numbered entity IDs.
- Optionally one or more dimmable light entities per channel (individual lights or Home Assistant light groups). Channels without lights are simply ignored for light control.
- The light integration must support restoring brightness for the previous-brightness behavior.

## Channel selection and button mapping

The channel indicators are numbered from left to right: channel 1 is on the left, channel 2 in the middle, and channel 3 on the right. Press the separate **channel selector button** to cycle between channels. Pressing the scroll wheel itself runs the configured action for the currently selected channel.

| Remote channel | Indicator position | Rotate right | Rotate left | Press wheel |
| --- | --- | --- | --- | --- |
| 1 | Left | Button 1 | Button 2 | Button 3 |
| 2 | Middle | Button 4 | Button 5 | Button 6 |
| 3 | Right | Button 7 | Button 8 | Button 9 |

## Installation

1. Publish `ikea_bilresa_scroll.yaml` to your GitHub repository.
2. In Home Assistant, go to **Settings > Automations & scenes > Blueprints > Import Blueprint**.
3. Paste the GitHub URL of the YAML file and import it.
4. Create an automation from the blueprint.
5. Select the BILRESA scroll-wheel device once (type its name in the picker to search) and choose lights for the channels you want to use. Leave unused channels empty.
6. Set the desired dimming step, optionally configure double-press and long-press actions for each channel, and save.
7. Disable any older automation controlling these same events to prevent duplicate actions.

## Automatic button detection and troubleshooting

The blueprint detects the nine event entity IDs of the selected Matter device at automation setup. For example, `event.bilresa_scroll_wheel_button_1` through `event.bilresa_scroll_wheel_button_9` form a numbered family. Names in other languages and a common collision suffix (e.g. `_1_2` through `_9_2`) are supported. All nine IDs must have a common prefix and consistent numbering. Missing or ambiguous families are deliberately ignored rather than assigning a wrong button.

If the remote does not respond:

- Open **Settings > Devices & services > Matter > your BILRESA device** and enable all nine event entities.
- Verify the entity IDs retain consistent button numbers 1–9.
- Reload automations after renaming event entities or enabling previously disabled entities.
- Inspect the automation trace when a button is pressed.

## Upgrading from a previous version

This version replaces the nine manual event inputs with one required device input. Create an automation from the updated blueprint, select the remote, and transfer your existing light selections and optional actions. Disable the old automation when testing the new one. The optional press actions still default to empty lists.

## Attribution

The automation's original scroll behavior was informed by [fangathome/ikea_bilresa_scrollwheel](https://github.com/fangathome/ikea_bilresa_scrollwheel). This blueprint consolidates the three channels, adds grouped light control and custom press actions, makes the entity mapping configurable, and removes the fixed startup brightness.

## Verification

The YAML structure, blueprint input references, automatic device mapping, and template dispatch logic have been checked outside Home Assistant. An import and live functional test with a Matter-connected BILRESA remote are still needed before claiming runtime compatibility.

See [Home Assistant's blueprint documentation](https://www.home-assistant.io/docs/blueprint/schema/) and [light actions](https://www.home-assistant.io/integrations/light/).
