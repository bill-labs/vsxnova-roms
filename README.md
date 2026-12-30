# VSXNova ROM collection

Optional machine firmware, peripheral ROMs and disk images for VSXNova.

## Using the collection

In the Qt manager, select the directory containing `msx1`, `msx2`, `msx2p`
and `disk` under **Settings → General → ROM folder**. Choose **Original ROM**
when configuring a machine. C-BIOS is included with VSXNova and does not need
this collection.

For the command-line application, pass the collection directory with `-roms`
and choose native firmware and a machine:

```sh
vsxnova-sdl -roms path=ROM_DIRECTORY -firmware native -machine msx2plus
```

Machine types are `msx1`, `msx2`, `msx2plus` and `turbor`. Use copies of
writable disk images when you want to preserve the originals.

## Machine firmware

| Directory | Firmware |
| --- | --- |
| `msx1/` | Yamaha MSX1 BIOS and BASIC from the Soviet classroom machines. |
| `msx2/` | Yamaha MSX2 BIOS, BASIC and SUB-ROM from the Soviet classroom machines. |
| `msx2p/` | Panasonic FS-A1WX MSX2+ BIOS and BASIC, plus a patched FS-A1WX-family SUB-ROM. |
| `turbor/` | Panasonic FS-A1GT Turbo R BIOS, BASIC, SUB-ROM, FM/MIDI BASIC and startup animation. |
| `kanji/` | Panasonic Kanji character ROM and Kanji BASIC driver, used with the Japanese machine profiles. |

The `msx2p/bios.rom` and `msx2p/basic.rom` files concatenate to the known
FS-A1WX main ROM (SHA-1 `e90f80a61d94c617850c415e12ad70ac41e66bb7`). The
Kanji ROM and driver match files catalogued for the FS-A1WX; those same data
are also used by other machines. See the [FS-A1WX ROM catalogue](https://data.spludlow.co.uk/mame/machine/fsa1wx).

### Patched MSX2+ SUB-ROM

`msx2p/xbios.rom` differs in three bytes from the catalogued FS-A1WX SUB-ROM
(SHA-1 `fe0254cbfc11405b79e7c86c7769bd6322b04995`). At file offsets
`057Eh–0580h`, the startup settings change from `01 0D 01` to `00 08 02`,
selecting the SCREEN 0 / 40-column defaults. All other bytes match the
catalogued SUB-ROM. The current image's SHA-256 is recorded in `manifest.json`.

## Classroom networking

| File | Contents |
| --- | --- |
| `net/rs232.rom` | Yamaha Serial I/O Unit firmware for the first-generation classroom adapter. |
| `net/midinet.rom` | Yamaha Classroom Network 3.0 firmware with VSXNova compatibility fixes for the BIOS version check, split DOS buffers, binary send/receive, and polling after baud rate changes. |
| `net/cpm-netshell.rom` | Yamaha pupil CP/M 2.2 NET-SHELL ROM with mapper and RAM disk fixes. |
| `media/msxcpm.dsk` | Yamaha teacher CP/M 2.2 NET-SHELL disk with the same fixes and the NPIP version check patch. |

The MIDINET and SENDER patch sources and build instructions are maintained
in the VSXNova source tree under `tools/rom-images`, rather than in this
collection. The VSXNova classroom adapter models the network wiring.

### NET-SHELL mapper fixes

The original segment probe loops at 4 MiB because every value of its
eight-bit counter selects a different segment. Both images now count
from one and treat a wrap to zero as 256 segments. The RAM disk uses
the first suitable mapper. With a Musical Memory Mapper in slot 2-0
this can be the cartridge's 1 MiB. The patch also restores the system
page when the internal mapper supplies the port readback, and disables
the RAM disk on H: when only four segments are available.

For more than 256 blocks the firmware uses a two-byte block number and
sets the extent mask to zero. At 4 MiB the directory holds 256 entries
and occupies four 2 KiB blocks. On MSX2, MSX2+ and Turbo R, a CP/M
program filled H: and checked every record after reopening the file.
On a 4 MiB machine without MMM, the teacher disk left 4,024 KiB free
and the pupil ROM left 3,992 KiB free after installing its utilities.

The [source and build instructions](https://github.com/thumbelina-project/msxbox-new-3/blob/07ce9f2/tools/rom-images/README.md)
use the original pupil ROM and either the original teacher disk or the
earlier NPIP-patched disk. The [CP/M audit](https://github.com/thumbelina-project/msxbox-new-3/blob/07ce9f2/docs/cpm-audit.md)
lists the tested configurations. Use VSXNova 07ce9f2 or later for
`CALL CPM` with folder drives and this ROM.

## Disk firmware and utilities

| File | Contents |
| --- | --- |
| `disk/disk.rom` | Yamaha MSX-DOS 1 Disk ROM. |
| `disk/sunrise250.rom` | Sunrise ATA/IDE BIOS 2.50. |
| `Nextor-3.0/nextor3.rom` | Nextor 3.0.1 with the VSXNova virtual sector driver. |
| `Nextor-3.0/nextor3-sunrise.rom` | Nextor 3.0.1 with Sunrise IDE, VSXNova floppy dispatch and virtual-device names. |
| `media/nextor-tools-3.0.dsk` | Nextor 3.0.1 utilities disk. |

The Nextor build tools and original input images are in the VSXNova source
tree under `tools/rom-images`.
The Nextor and Sunrise license notices accompany their images in `Nextor-3.0/`.

## SymbOS

`SymbOS/drivers/-VSXNOVA.DRV` is the VSXNova storage driver, displayed as
`VController`. `SymbOS/drivers/NETD-VIR.EXE` is the SymbOS network daemon
with the VSXNova Virtual Ethernet adapter. Their GPL notice is in
`SymbOS/drivers/COPYING`. The corresponding VSXNova source and build
instructions are in its source tree under `drivers/symbos`.

## Optional peripherals

| File | Contents |
| --- | --- |
| `net/svi757-rs232.rom` | Spectravideo SVI-757 RS-232C firmware. |
| `net/denyotcp.rom`, `net/denyoeth.rom` | DenYoNet TCP/IP and Ethernet UNAPI BIOS. |
| `media/msxinet.dsk` | Networking tools, including InterNestor Lite. |
| `extra/painter.rom` | Yamaha THE PAINTER 1.0. |
| `sound/fs-ca1.rom` | Panasonic FS-CA1 MSX-AUDIO firmware. |
| `sound/sfg-01.rom`, `sound/sfg-05.rom` | Yamaha SFG music BIOS images. |
| `sound/yrw801.rom` | Yamaha YRW801 wave data for MoonSound. |
| `sound/ym2608_adpcm_rom.bin` | Yamaha YM2608 rhythm data. |
| `sound/fv1/rom-bank.bin` | Seven published Spin FV-1 factory effects; slot 5 is unpopulated. |

Spin program authors, sources and terms are recorded in `sound/fv1/NOTICE.md`.
`manifest.json` records image sizes and SHA-256 checksums. The files remain
subject to their respective rights holders' terms.
