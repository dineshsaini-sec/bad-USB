# USB Keystroke Injection Demo (RP2040)

An educational project showing how a small USB board can pose as a keyboard and type commands into an unlocked computer. Built with a Waveshare RP2040-One and CircuitPython 10.2.1.

## What the demo does

When plugged into an unlocked Windows machine, `code.py`:

1. Waits one second.
2. Opens the Run box (Windows + R).
3. Types a command that opens an online fake "blue screen" page in Chrome.
4. Waits three seconds, then presses `F` for full screen.

The demo is harmless: it only displays a web page. It shows that anything a user can type, a device like this can type too.

## Files

| Path | Purpose |
| --- | --- |
| `Essentials/code.py` | The keystroke script, which runs automatically |
| `Essentials/boot.py` | Disables the USB storage drive and enables the keyboard |
| `Essentials/lib/` | CircuitPython libraries, including `adafruit_hid` |
| `bsod.html` | A separate mock blue screen page; `code.py` does not use it |
| `flash_nuke.uf2` | Wipes the board's flash memory for recovery |

## Setup

1. Hold **BOOT**, connect the board by USB, and wait for the `RPI-RP2` drive.
2. Copy the CircuitPython firmware for the [Waveshare RP2040-One](https://circuitpython.org/board/waveshare_rp2040_one/) onto it. The board restarts as `CIRCUITPY`.
3. Copy the `adafruit_hid` folder from the [CircuitPython library bundle](https://circuitpython.org/libraries) into `lib/`.
4. Copy `code.py` to the root of `CIRCUITPY`. It starts running as soon as it is saved, so save your work first.
5. Copy `boot.py` last.

> **Warning:** after `boot.py` takes effect, the board no longer appears as a drive. To change it again, hold **BOOT** while connecting, copy `flash_nuke.uf2` onto `RPI-RP2`, then repeat the setup.

## Requirements and limitations

- The computer must be unlocked.
- Assumes a US keyboard layout and an installed Chrome browser.
- The demo page needs internet access.
- Fixed delays can fail on a slow computer.

## Detection and prevention

- Lock the screen whenever you step away.
- Use device installation restrictions to allow only approved USB hardware.
- Enable Plug and Play auditing and watch for new keyboards (Event ID 6416).
- Watch for unusual programs or web addresses launched from the Run box.
- Check the `RunMRU` registry key, which records Run box history.
- Teach users not to plug in unknown USB devices.

## Disclaimer

For education and authorised testing only. Use it on your own equipment or with written permission.
