# Three 64DD disks on a cartridge-only N64

[Source, build and input recordings](https://github.com/daevangelion/experiments/tree/si-mux/SI/randnet/titles) · [Results](https://github.com/daevangelion/experiments/blob/si-mux/SI/randnet/titles/metrics.txt)

This experimental launcher boots three specific uncompressed 64,931,840-byte NDD releases using the SC64 SD interface and 8 MiB of RDRAM. It runs as an N64 cartridge without an IPL image or an attached disk drive. The package contains the launcher, SC64 modules and tooling. Supply your own extracted disk. Original disks, patched game code, saves and memory dumps are excluded.

| Profile | Input | IPL blocks | Load address | Program CRC32 | Resident base |
|---|---|---:|---|---|---|
| SM64 | SM64Disk-patched.ndd, WigglerFix | 54 | 80400000 | 98a441d0 | 80491400 |
| DMBJ | NUD-DMBJ-JPN, ozidual sealed | 31 | 80000400 | 58bbf525 | 80027000 |
| SimC | SimCity 64 English VWF v0.6.38 | 22 | 80000400 | 3749de10 | 80034e00 |

## Prepare an SD card

Use a spare backed-up card. Extract the package on the host. Run the following in the extracted directory with a new output directory per title.

    python3 card.py /path/to/game.ndd stage --folder

Copy the contents of stage to the card root. For example, a DMBJ card has DMBJ.z64, DMBJ.ndd, DMBJ.drv, DMBJ.cow and DDSTART.CFG. Launch the Z64 from the flashcart menu. There is one active DDSTART.CFG per card. Keep each profile's handoff file with the corresponding driver, base disk and overlay. When changing titles back up the old handoff and existing saves. Copying a new blank COW over an existing one erases its progress. The menu's existing Randnet-only disk picker is separate. This test launches the cartridge directly.

Use contiguous files on FAT32 or exFAT. The launcher validates cluster chains and rejects overlapping extents before raw SD access. Use only trusted modules. They execute native code. Real SC64 timing, the entire menu reset path and physical card durability are unverified. This is an emulator-tested build.

## Interception

card.py matches the full input SHA-256. The guest checks the boot length and CRC before installing the selected driver. It stages the boot program, uses the disk ID area at 800001a0, records the base and overlay extents, and replaces selected entry points with MIPS jumps. The trampoline runs outside both the staged source and destination. It flushes caches and transfers control via the uncached alias. All addresses in profile.h are offsets from 80000000 except the queue callback.

The replacement code occupies space in the unused drive implementation. test-layout.py checks that the hook sites do not overwrite the driver, buffers, directories or state. The driver build allocates 16 KiB per module, with a fixed callback order in resident.c. Keep the linked module and launcher together. A changed toolchain may change function addresses.

* SM64 submits early LEO command blocks. The driver reads commands 5 and 6 and posts status in byte 4 after synchronous I/O. Its boot address and command ABI differ from both retail disks.
* DMBJ calls several manager constructors through a library wrapper. The save/load and bonus artwork screens use synchronous command submission with message completion through 80036510.
* SimCity uses type 2 zone ordering, with the first writable LBA at 2538 minus 24. Its queue callback is 8003c610. The save path reads the clock through 8003c490 and waits on a private queue. A return-only stub can leave the caller blocked. Clock reads return a fixed June 2000 value. Clock setting and seek acknowledge completion without hardware effects.

The cartridge launcher uses the shared storage code in menu/boot.h, menu/cow.h and menu/io.h. The code models a mounted disk. It has no actual ejection, disk exchange, seek latency, modem emulation for DMBJ, or asynchronous drive scheduling. Driver calls assume serialized block I/O. This is a whitelist of title ABIs. Other revisions need their own program checks, hooks and working-space analysis.

## Saves

SM64 and DMBJ use a 32 KiB COW1 file. SimCity uses 64 independent COW1 banks in a 2 MiB file. Each group of 32 sectors maps to bank (sector >> 5) & 63. The driver checks both directory sectors on a bank switch. Each bank has 61 usable 512-byte slots and one replacement slot. A bank can fill even while other banks have room. Directory checksums and alternating commits protect individual sector updates. There is no transaction spanning a complete game save. Clean writes are skipped. The guest can report a disk error if the overlay fills. The original NDD remains the immutable source.

## Reproduce

Start in SI/randnet with the dependencies in its README. Use the Ares fork at 06130778b7e2910041a9ba44436aeae99fba9dec and SummerCart64 at a1e7996d2cbece686820a5c785029c68514f17b0. For the optional software RDP, use [angrylion-rdp-plus](https://github.com/ata4/angrylion-rdp-plus/tree/9c8b9ed3e7d7f00dff8bc872ccdd3fba1a3673fc) at that revision. Build from your own checkout. No renderer sources or linked emulator are included.

    bash sd.sh "$SC"
    bash titles/build.sh "$SC"
    python3 titles/test-layout.py
    ANGRY="$ANGRY_ROOT/src/core" bash ares.sh "$ARES"
    python3 titles/card.py "$NDD" obj/disposable.img
    python3 titles/run.py "$ARES" obj/disposable.img titles/DMBJ.pad obj/first
    python3 titles/run.py "$ARES" obj/disposable.img titles/DMBJ-reload.pad obj/second
    python3 titles/audit.py "$NDD" obj/disposable.img

Use a fresh output directory for each run. The frame captures and sector logs are local. Review obj/second/obj/frame.ppm to verify the application state. Completing a pad alone does not prove a save. For SM64 replay SM64.pad, SM64-copy.pad and SM64-reload.pad on the same disposable image. The second run copies slot A into the initially unused B. CURSOR=1 optionally records file-select pointer coordinates at input boundaries. Controller recordings contain frame count, stick X, stick Y and button number. Input timing is sensitive to emulator changes.

The stock headless runner lacks a drawing backend for these titles. The optional adapter passes command spans to the software renderer, handling partial commands across writes and generating the Ares DP interrupt on full sync. Graphics remain imperfect, particularly surface textures, pointers and the city map. SD counts include FatFs and driver access. They measure the model, not physical SD bandwidth.

The launcher uses the FatFs sources covered by SI/randnet/FatFs-LICENSE.txt and the boot block described in SI/README.md.

## SimCity test notes

Use a fresh disposable card and SimC.pad. The practice route enters mayor and city names, queries a road, opens the File palette and saves a city. SimC-reload.pad starts a separate process on a populated card. On-screen results and sector validation are described in metrics.txt. To test rejection paths on an extracted copy, run the following from SI/randnet.

    python3 titles/reject.py "$NDD" "$ARES"

The test builds temporary images with a modified boot byte, an incompatible DMBJ module and an undersized save. Expected failure markers are 7, 102 and 105 in hex. No SD write should occur.

### Diagnosing the city save screen

The game's type-2 capacity routine at 80038ab0 indexes a halfword table at 80060248. Element 2 is 2538. Subtracting 24 system blocks gives 2514. An earlier lab profile used 1930 and displayed bad-slot warnings. Those warnings were an address translation bug. Discard scratch cards made with that prototype.

The date renderer at 804a3d10 draws exactly four ASCII digits of the year. The RTC structure used in this revision starts with a reserved byte, then the two BCD year bytes. Supplying the year at offset zero shifted June into the year field. The glyph lookup consumed a string terminator, and the guest took an address exception at 802013b0. The corrected guest returned 00 20 00 06 21 12 00 00. The diagnostic save record decoded to 2000, 6, 21, 12, 0. The clock is fixed, so the date is independent of the host wall clock.

### Rebuild the distribution

From SI/randnet run python3 titles/package.py after building the launcher. It includes only a fixed list of redistributable files. The source for the drive callbacks is in titles/resident.c, menu/sectors.c and sc64.h. The upstream software renderer is optional and used only for host testing. It is excluded from the archive.
