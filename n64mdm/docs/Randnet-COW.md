# Randnet cartridge launcher for N64FlashcartMenu

[Build, patches, source and captures](https://github.com/daevangelion/experiments/tree/si-mux/SI/randnet/menu) · [Menu source revision](https://github.com/n64brew/N64FlashcartMenu/tree/99b885907767c953a58b8d600484b2401d77165d)

**Experimental SC64 build for DRDJ01 and 8 MiB RDRAM.** The standard Ares N64 ran the launcher without a 64DD, IPL or modem ROM. The menu was cross-compiled. Its two storage callbacks were exercised with the real INI parser, a host filesystem and a mock reboot. The Ares run begins at the launcher with a prepared handoff file. The complete menu-to-cartridge reset and physical SC64 remain untested.

## SD setup

Use a spare backed-up card. Keep a separate original NDD. The launcher writes raw sectors inside a preallocated overlay and expects exclusive access. Only install trusted drivers because they execute as native code. Back up any existing menu and DDSTART.CFG before installing.

| SD destination | File |
|---|---|
| /sc64menu.n64 | sc64menu.n64 |
| /menu/dd.ini | dd.ini |
| /menu/dd/launcher.z64 | launcher.z64 |
| /menu/dd/sc64.drv | sc64.drv |
| /menu/dd/saves/ | Create this directory or change storage in dd.ini |

Select a DRDJ01 NDD and press A. The patched disk view offers **Save beside disk** and **Save in configured folder**. Both create or resume DRDJ.COW (32 KiB). Use a separate folder for each disk. Back up legacy DRDJ.work files separately. This version does not import them. Replace launcher, driver and menu together. DDSTART.CFG now contains three 256-byte NUL-padded paths in order (driver, base disk, overlay). Both disk and overlay must be contiguous and disjoint. Other titles retain the stock workflow.

## Copy-on-write storage

The version 2 module intercepts Randnet LEO transfers. Reads look up a 512-byte sector in the overlay before accessing the base. Initial boot code comes from the base. An unchanged write costs one read and no writes. For changed data the driver writes an unused payload slot, then publishes the updated map in the alternate header sector. The previous map stays intact until the next commit. On boot the launcher selects the newest valid directory with matching boot-code fingerprint and generation parity. Only two blank headers initialize a new overlay. A data checksum failure returns an I/O error. The fingerprint covers the boot program only, so it cannot distinguish saves or revisions with identical boot code.

Each big-endian COW1 header contains magic, fingerprint, generation, 62 sector keys (index plus one), 62 payload checksums and a header checksum. See cow.h and io.h. One slot stays free for replacement. **61 distinct modified sectors** fit (30.5 KiB). Reverting data to base contents still uses a slot. A new sector at capacity returns error 5. Partial multi-sector writes can persist. Recovery depends on ordering and sector integrity on the card. No hardware power-cut test was performed.

Start the private reader as described in SI/randnet/Randnet-live.md. On a hardware bench the intended host command from SI/randnet is

    NO_DD=1 LIVE_READER=1 FROGFIND=http://127.0.0.1:18640 python3 usbpeer.py /dev/ttyUSB0

Use the correct exclusive serial endpoint, pyserial, libslirp and a free loopback port 80. This toggles DTR. The lab serves local registration fixtures. Use dummy values only. The two live links fetch IANA and W3C through a loopback FrogFind reader with a restricted curl fetcher. Search and unrestricted external sites are outside this test.

## Reproduce

Use the SI fork and build dependencies in SI/randnet/README.md. Set SC to SummerCart64 a1e7996d2cbece686820a5c785029c68514f17b0, ARES to the patched Ares checkout, and NDD to the extracted original. From SI/randnet, with a fresh output path and the reader running, run

    bash nat.sh
    bash ares.sh "$ARES"
    bash sd.sh "$SC"
    bash menu/build.sh "$SC"
    python3 menu/card.py "$NDD" obj/test.img --english
    cp obj/test.img obj/pristine.img
    SD_STATS=1 python3 menu/replay.py menu/launcher.z64 obj/test.img "$ARES" 2>obj/browser.log

The replay uses the English-only IPS for controller positioning. The modem and disk hooks are installed at runtime. card.py supports --fat32 and defaults to exFAT. The harness places the lab files at the volume root and synthesizes the corresponding DDSTART.CFG. Only use disposable images with --plugin. It enables SD writes. Inspect obj/live15.png and obj/live18.png. Timings and live content may change.

For a persistence check after the replay, or to start the Japanese version on a second fresh card made without --english, run

    SC_SD=obj/test.img SC64=1 SD_WRITABLE=1 NO_DD=1 MODEM_FD=0 CONTROL=1 HEADLESS=1 obj/run64 menu/launcher.z64 - "$ARES/ares/System/Nintendo 64/pif.ntsc.rom" 1800 <menu/cold.pad

This offline check ends before dialing. See metrics.txt for the live exFAT run and the interleaved cold-start comparison. The baseline is experiments commit 5e41734409e44b9eb8919e4c132d2e3e64b5bada. For the benchmark supply populated independent cards and the matching launchers. Use these commands from SI/randnet.

    python3 menu/audit.py obj/pristine.img obj/test.img
    python3 menu/bench.py "$ARES" "$OLD_ROM" "$OLD_CARD" menu/launcher.z64 obj/test.img
    gcc -Wall -Werror -O2 menu/test-cow.c -o obj/testcow && obj/testcow
    bash sdguest.sh "$SC" --plugin probe
    python3 menu/probe.py "$ARES" /path/to/disks/*.zip

The probe is a destructive test for disposable images. The script builds a fresh card for each 64,931,840-byte NDD inside the supplied archives. It uses the N64 storage code to modify two sectors across a boundary near EOF and checks the merged bytes on a second boot. It checks the entire base against the input after each run. It never executes those disks. Only DRDJ01 has runtime hooks. The host test covers identical writes, failed payload and directory writes, corruption, bounds, capacity and replacement when full. Historical stock and title screenshots predate the overlay.

## Menu build and libcart

Use a fresh recursive checkout of n64brew/N64FlashcartMenu at 99b885907767c953a58b8d600484b2401d77165d, including Reality Development Kit db6698d2dcf744353053bdfde152761b6e0e3275. Use its CI GCC toolchain and export N64_INST. Set PLUGIN to the absolute SI/randnet/menu directory. Run in the menu checkout

    git apply "$PLUGIN/N64FlashcartMenu.patch"
    (cd libdragon && bash build.sh --no-examples)
    make -j4
    cmp output/sc64menu.n64 "$PLUGIN/sc64menu.n64" || echo "Check build timestamp and toolchain differences"

The menu build excludes background music. The binary includes build metadata. The upstream menu and modifications are provided under AGPLv3, see LICENSE-menu.md. The launcher uses the FatFs sources from SummerCart64 under SI/randnet/FatFs-LICENSE.txt and the public domain boot block identified in SI/README.md. From SI/randnet run bash menu/check-menu.sh "$MENU" to test both choices against the patched checkout.

The optional libcart.patch adds cart_bind_plugin for the RDRAM sector operations. Copy cart_plugin.h to libdragon/src/libcart/ and apply the patch in libdragon, then rebuild the library. This variant compiled. Passing NULL restores native dispatch. The menu uses its built-in card access to load the launcher. The resident browser driver invokes the same CAR1 callback ABI directly after the menu has exited. The initial FatFs mount and USB modem are SC64-specific. Additional carts need a bootstrap and transport implementation.

## Reverse engineering

The launcher verifies file length and the boot program CRC32 (d6d1fd32 original or 52606728 previous SC64 patch), walks FatFs cluster links, then loads the 16 KiB SD module. It patches RAM before the cache-invalidating trampoline. The module supplies 17 entry points including drive presence, initialization, capacity, disk ID, BCD clock, seek, version, LBA conversion and block transfers. Several manager operations are success stubs. Completion uses the existing osSendMesg at 80030df0. Reads and writes run synchronously under the PI lock. Clock data is fixed to June 21, 2000. No DD drive timing or error recovery is modeled.

| RDRAM | Purpose |
|---|---|
| 80015db8 | Replacement TOM installer |
| 80023000 | Resident disk services |
| 80024000 | CAR1 sector callback table and SC64 commands |
| 80024600 | 512-byte read-modify-write buffer |
| 80024800, 80024a00 | Current and pending COW directories |
| 80024ff0, 80024ff4 | Base and overlay starting sectors |
| 80025000 | Embedded modem payload copied to 8063d790 |

The old failure at 8000076c was reachable from the drive-presence probe. Later stalls came from code waiting on the absent LEO manager queue, including version and seek. The registration parser at 8000f168 constructs PROXY01 from a template. Supplying the unexpanded template led to invalid DNS queries. NO_DD selects the corrected fixture. No DD IPL timing override is required.
