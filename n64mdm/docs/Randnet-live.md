# Randnet on SC64, live reader and PI experiments

[Source, patches, ROMs and measurements](https://github.com/daevangelion/experiments/tree/si-mux/SI/randnet)

## What ran

On the Ares SI fork, the DRDJ01 browser with the combined English and SC64 IPS registered a dummy account, saved the name EE and displayed two live documents. The controller recording uses R twice to switch from hiragana through katakana to uppercase ABC. The menu graphics and keyboard labels are replacements. The underlying radial layout, kana modes and IME are native. The patch has 235 text records and eight new GIFs. Japanese remains in the R-menu art, help, secondary forms and some messages. Translation coverage beyond the recorded path is unverified.

The browser used its TCP client and PPP over a synchronous SC64 USB model. The local peer handled registration, DNS and the HTTP gateway. A loopback copy of ActionRetro/FrogFind read.php used Readability on pages fetched with curl over HTTPS. The reader wrapper allows three URLs and rejects others. No real membership services, public search engine or physical SC64 were exercised. The guest receives filtered HTTP. TLS terminates on the host.

| Guest page | HTTP body bytes |
|---|---:|
| Reader home | 242 |
| [IANA Example Domains](https://www.iana.org/help/example-domains) | 1,292 |
| [W3C WWW proposal](https://www.w3.org/History/1989/proposal.html) | 12,242 |

These include navigation markup. W3C hit the 12,000-character excerpt limit. Each 5,753-frame replay also received 180 and 25 bytes for local setup. FAT32 and exFAT staging runs recorded 10,431 and 10,398 USB exchanges respectively, including idle polling. Counts vary with host scheduling. They do not measure physical throughput. See live-results.txt and captures latin.png, tiles.png, iana.png and w3c.png.

## Reproduce from SI/randnet

Use the README dependencies, original IPL and ZIP, and the handoff in SC64.md. Build with bash nat.sh and bash ares.sh "$ARES". Prebuilt IPS files and the accessory in sc64.zip avoid rebuilding. For bash scbuild.sh install ImageMagick and set FONT to a DejaVuSans-Bold.ttf path. Do not distribute generated disk or SD images.

Check out ActionRetro/FrogFind at d70edb9f2e6c098db3f44943cd671ddcf3088ff9. Install PHP with DOM and mbstring, curl and Composer. Run composer install inside that checkout. Run the two commands in separate terminals, with FROG set to its absolute path. The wrapper generates a temporary reader under a private web root. Leave the lab isolated and use dummy input only.

    python3 hostfrog.py "$FROG"
    python3 replay.py "$IPL" "$DISK" "$ARES"

Inspect obj/live12.png, live14.png, live17.png and live20.png. Frame pacing, page availability and the upstream HTML affect replay. The harness captures results without classifying the screenshots.

## SD path

Use Polprzewodnikowy/SummerCart64 a1e7996d2cbece686820a5c785029c68514f17b0 as SC. NDD is the original extracted disk. The builder checks the hash, applies stock or SC64 modem selection and optional English, then creates a new file. Choose dd for a plain NDD or fat32 or exfat for a 128 MiB superfloppy with RANDNET.NDD. Existing paths are refused. The filesystem choice controls packaging. The browser still has its LEO driver.

    bash sd.sh "$SC"
    python3 drivers.py "$NDD" obj/card.img --modem sc64 --filesystem exfat --english
    SD_IMAGE=obj/card.img python3 replay.py "$IPL" "$DISK" "$ARES"
    bash sdguest.sh "$SC" obj/card.img "$ARES"

The host FatFs stage remounts and checks the entire 64,931,840-byte file. SHA-256 for the tested combined file was 6a7caae870eee1dfdeaf3240beeff9be44f120b1137b9ff0c0c80b8f017f7a42. SD_IMAGE loads that file into an ephemeral DD after checking against the requested patches. Changes are discarded. This path still needs the ZIP and IPL.

The separate sdguest.z64 probe runs on the ordinary NTSC N64 model without any DD image or IPL. It builds FatFs read-only and uses SC64 i, I and s commands to fetch 512-byte sectors through PI at 0x1ffe0000. Both volume types passed the boot read at offset 0x738c0, length 394,400, CRC32 52606728. The probe expects this specific SC64-patched boot payload. See FatFs-LICENSE.txt for the embedded library.

To continue after the 600d marker, omit PROBE and run

    SC_SD=obj/card.img MODEM_FD=0 SC64=1 NO_DD=1 HEADLESS=1 obj/run64 sdguest.z64 - "$ARES/ares/System/Nintendo 64/pif.ntsc.rom" 700

Invalidate caches before overwriting the bootstrap. Without this, Ares repeatedly executed around 80000480. With invalidation and the four region bytes, the original disk entry runs and stalls at 8000076c. A temporary substitution of the expected DD IPL timing word at the comparison around 80022970 left the same loop. A real DD-free browser still needs resident file I/O, LEO completion events, geometry, RTC and save handling. This probe overwrites its own driver on handoff. The model implements only synchronous sector reads and assumes an initialized card.

## PI Ethernet

    NO_DD=1 bash vprobe.sh - "$ARES"

vnet.z64 negotiates VERSION_1 against a minimal virtio-mmio v2 net model at physical 1ffd0000. The big-endian CPU swaps register values and writes little-endian split rings in uncached RDRAM. Wait for PI idle after every write or subsequent writes can disappear. RX queue 0 and TX queue 1 each reuse one contiguous descriptor with a 12-byte header. The model connects to libslirp directly at Ethernet level. ARP for 10.0.2.2 and IPv4 ICMP echo both passed guest checks, returning 600d. TX frames were 42 bytes each and RX frames were 64 and 60 bytes. The synchronous callback logs RX before TX.

This is a polling prototype for trusted diagnostic ROMs only. It lacks descriptor chains, full feature validation, interrupts, realistic DMA contention and production reset semantics. Randnet still uses the PPP modem. No browser TCP over virtio was tested.
