# Lily58

My [QMK](https://github.com/qmk/qmk_firmware) layouts for the Lily58, the split keyboard I built and soldered by hand. The story is in [How I stopped looking at my keyboard](https://mbastakis.com/blog/how-i-stopped-looking-at-my-keyboard/#fifty-eight-keys-and-a-soldering-iron), where you can also click through the layers.

| File | What it is |
| --- | --- |
| `keymap.c` | Dvorak first, QWERTY second. This is the one drawn in the post |
| `lily58-mbastakis.json` | The latest one, with QWERTY first and Dvorak second |

In both of them, the thumbs open the layers:

- **Left thumb:** arrows on H, T, N and S (J, K, L and ; on QWERTY), Home, End, Page Up and Page Down on the left hand, and the F keys on top.
- **Right thumb:** the mouse on the same four keys, with its buttons above them, plus volume and media keys. Esc switches to the first layout and Tab to the second.

## Change it and flash it

1. Open [QMK Configurator](https://config.qmk.fm) and upload `lily58-mbastakis.json`. Don't use Safari for this.
2. Change what you want. Don't add layers after empty layers.
3. Download the JSON as a backup, then compile and download the firmware, a `.hex` file.
4. Open the file in [QMK Toolbox](https://qmk.fm/toolbox), turn on Auto-Flash and press the reset button next to the microcontroller.

## License

GPL-2.0, like QMK.
