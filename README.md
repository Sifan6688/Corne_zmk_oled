# Corne (crkbd) — ZMK config with ZMK Studio

Corne (crkbd), 6-column, 42 keys, on two `nice_nano_v2`, with OLED enabled and
runtime keymap editing through [ZMK Studio](https://zmk.studio).

Pinned to **ZMK v0.3.0** (latest release, 2025-08-01). `config/west.yml` and
`.github/workflows/build.yml` use the same tag — bump both together.

## Files

| File | Purpose |
| --- | --- |
| `config/west.yml` | ZMK revision pin (`v0.3`) |
| `config/corne.keymap` | Layers + behaviors |
| `config/corne.conf` | Shared Kconfig (display, power, BLE, debounce) |
| `build.yaml` | Build matrix; Studio is enabled for the left half only |

## Layers

Layers are numbered by the order they appear in the keymap node — this is what
`&lt` takes as its first parameter, so the `#define`s at the top of the keymap
must stay in sync with that order.

| # | Name | Activated by | Contents |
| --- | --- | --- | --- |
| 0 | Base | — | QWERTY, caps lock, thumb mods |
| 1 | Numbers | hold right inner thumb (`&lt NUMBERS_L SPACE`) | digits on the top row |
| 2 | Bluetooth | hold left middle thumb (`&lt BT_L SPACE`) | BT profile select/clear, `!@#$%^&*()` via `LS(number)`, Del |
| 3 | System | hold left outer thumb (`&lt SYSTEM_L SQT`) | `&sys_reset` / `&bootloader`, Studio unlock |

There is no arrow layer and no arrow keys in this keymap.

## Thumb cluster

```
left hand                                  right hand
| SYS ' | BT sp | Ctrl/Win |   | NUM sp | LSHFT | Alt ' |
```

- `&lt SYSTEM_L SQT` — hold for the system layer, tap `'`
- `&lt BT_L SPACE` — hold for Bluetooth, tap space
- `&mt LCTRL LEFT_WIN` — hold Ctrl, tap Win/Start
- `&lt NUMBERS_L SPACE` — hold for numbers, tap space
- `&kp LEFT_SHIFT` — plain shift
- `&mt LALT SQT` — hold Alt, tap `'`

## Resetting / flashing

`&sys_reset` and `&bootloader` are **source-specific**: the binding resets the
half it sits on. The System layer therefore carries one `&bootloader` on each
half (bottom-left-outer on the left, bottom-right-outer on the right) plus a
`&sys_reset` on the right, so both halves can be reflashed from the keyboard.

Flash order when switching firmware or keymaps: `settings_reset` → left → right.

## ZMK Studio

1. Build with the `corne_left_studio` artifact and plug in the **left** half.
2. Hold the System layer (left outer thumb) and press the **H** key
   (`&studio_unlock`, right hand row 2) to unlock the keyboard.
3. Edit the keymap at <https://zmk.studio> or in the native app.

Two things worth knowing:

- Locking is left at its default (`CONFIG_ZMK_STUDIO_LOCKING=y`), so the keyboard
  re-locks after the idle timeout and on disconnect.
- **Once you have edited the keymap in Studio, changes made to `corne.keymap` will
  no longer be applied.** You must run "Restore Stock Settings" in Studio first,
  otherwise the version stored on the keyboard wins.

## OLED

`CONFIG_ZMK_DISPLAY=y` enables the stock Corne OLED setup (default widgets:
layer status, battery, output). There is no custom widget or overlay in this
repo — if you want a custom screen you need a `corne.overlay` plus a status
screen/widget module.

## License

MIT — see [LICENSE](LICENSE).
