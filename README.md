# async.power

A power widget for the [Omarchy](https://omarchy.org) bar, with a battery icon that changes color with your charge level.

It is a customized clone of Omarchy's built-in `omarchy.power` widget.

## Features

- Battery icon in the bar (optionally with percentage), colored by level:
  - Charging: blue
  - On battery: green above 80%, yellow at 80%, orange at 30%, red at 20% and below
- Click for the power panel: charge status and level bar, battery size and health,
  time remaining or time to full, charge/discharge rate, last sleep time,
  a 24-hour usage chart, charge-limit ("battery saver") toggles and the power profile picker.
- Right-click the bar icon to show or hide the percentage.

## Requirements

- Omarchy with its Quickshell shell
- UPower (already part of Omarchy)

## Install

```bash
omarchy plugin add https://github.com/raghavdwd/async.power.git --enable
```

If the built-in power widget is still on your bar you will end up with two battery
icons; keep only one in your bar layout (`~/.config/omarchy/shell.json`).

## Customizing

The colors live in `batteryLevelColor` in `Panel.qml`. Edit the thresholds or the
hex values to taste; the plugin hot-reloads when the file is saved.
