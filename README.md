# Urchin with a dongle (ZMK)

ZMK config for the [Urchin](https://github.com/duckyb/urchin) 34-key split keyboard, set up the same
way as the TOTEM config on the `master` branch: a third controller acts as a dongle.

- **Dongle**: split central. Plugs into the computer (USB, or Bluetooth) and holds the keymap.
- **Left and right halves**: peripherals. They only talk to the dongle.

## Files

| Path | What it is |
| --- | --- |
| `build.yaml` | What GitHub Actions builds |
| `config/urchin.keymap` | The keymap (ported from the TOTEM keymap) |
| `config/urchin.conf` | Settings for all three parts |
| `config/info.json` | Layout for the [Keymap Editor](https://nickcoutsos.github.io/keymap-editor/) |
| `boards/shields/urchin/` | The keyboard definition: pins, matrix, layout, per-part settings |

The halves are built for a nice!nano v2 (or a pin-compatible nRF52840 clone). The dongle is built
twice, for a nice!nano and for a Seeed XIAO BLE: flash the one that matches your dongle and delete
the other entry from `build.yaml`.

## Flashing

Download the `firmware` artifact from the latest run in the Actions tab. To flash a controller,
plug it in, double-tap reset and copy the `.uf2` file onto the drive that appears.

1. Dongle: `settings_reset_<board>.uf2`, then `urchin_dongle_<board>.uf2`
2. Left half: `settings_reset_nice_nano.uf2`, then `urchin_left.uf2`
3. Right half: `settings_reset_nice_nano.uf2`, then `urchin_right.uf2`
4. Power all three, then reset both halves at the same time so they pair with the dongle.

The settings reset is only needed the first time, or when the parts refuse to pair.

Changing the keymap only requires reflashing the dongle.
