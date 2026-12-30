# Spin FV-1 factory effect programs

The seven `.spn` files are original hardware program sources published by
[Spin Semiconductor](https://www.spinsemi.com/programs.php) under the
Spin Semiconductor Open Reverb License. They were obtained from the
[Spin Semiconductor source mirror](https://github.com/mstratman/fv1-programs/tree/6feb3276757e229b69b1943e7858c6d4d04bd128/docs/files/spinsemi),
commit `6feb3276757e229b69b1943e7858c6d4d04bd128`, and preserved byte for byte.
Spin's Frank Thomson [explained the redistribution permission and attribution
requirements](https://www.spinsemi.com/forum/viewtopic.php?p=3248) on
19 May 2016, including publication of assembled binaries and source code.
These independent firmware programs retain their original terms.

| ROM slot | Effect | Source | Original author |
|---|---|---|---|
| 0 | Chorus-reverb | `rom_chor_rev.spn` | Keith Barr |
| 1 | Flange-reverb | `rom_fla_rev.spn` | Keith Barr |
| 2 | Tremolo-reverb | `rom_trem_rev.spn` | Keith Barr |
| 3 | Pitch shift | `rom_pitch.spn` | Frank Thomson |
| 4 | Pitch-echo | `rom_pt_echo.spn` | Frank Thomson |
| 6 | Reverb 1 | `rom_rev1.spn` | Keith Barr |
| 7 | Reverb 2 | `rom_rev2.spn` | Keith Barr |

Slot 5 is the unpublished production test program, discussed in
[the manufacturer's forum](https://spinsemi.com/forum/viewtopic.php?t=918).
Its 512-byte space in `rom-bank.bin` is filled with FF and is never executed.
VSXNova temporarily models that selection as a direct stereo audio path.

The binary is assembled from the published sources, using the hardware
assembler [ndf-zz/asfv1 1.2.7](https://github.com/ndf-zz/asfv1/tree/eef71eb329f1b499738db32d87bbd20c5ebbad2b)
in SpinASM-compatible numeric mode, with no modification of the original
sources. The build tool translates the two left-shift operators and leading
decimal dots of the flange program in a temporary copy, as described in
the [Audiofab USB Programmer manual, p. 7](https://static1.squarespace.com/static/50591569c4aa7e7ffccb9263/t/64da9b06da9ea828aa918075/1692048135751/Audiofab_USB_Programmer-v1.0.pdf).

SHA-256 of `rom-bank.bin`:
`39795fa900f25a14893a20d5db7a906a16868eb884cd6e4758e86f9f76ed7f25`.

The VSXNova Project assembly script is available under GPL-3.0-or-later. Its
source and license are in the VSXNova source tree under `tools/rom-images/fv1`.

To reproduce the bank from the pinned assembler, run from the collection root:

```
python3 ../msxbox-new-3/tools/rom-images/fv1/build.py /path/to/asfv1.py
```
