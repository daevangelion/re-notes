# DRDJ01 modem replacement and FrogFind

[Implementation and run instructions](https://github.com/daevangelion/experiments/tree/si-mux/SI/randnet/SC64.md) · [Metrics](https://github.com/daevangelion/experiments/blob/si-mux/SI/randnet/sc64-results.txt)

## Disk and loader

Target NUD-DRDJ01-JPN, unpacked NDD SHA-256 cbf11e7ca1bae6dcc06714fa06e766ec925cf5068553a9db1a81caa17409a011. For the 20 initial disk blocks, NDD offset equals virtual address minus 0x80000000 plus 0x734c0. This rule does not apply generally to dynamically loaded modules.

The original modem reader selects PI 0x18000040, 0x18100000 or 0x18200000. A standard SummerCart64 exposes ROM SDRAM starting at 0x10000000. The patch replaces the entry at 0x80015db8 with a fixed-address installer. Its arguments are workspace, workspace size, destination and capacity. It checks for 0x8063d790 and at least 16 KiB, initializes the workspace via 0x80017750, zeroes buffers via 0x80030960 and creates the two-entry message queue at 0x80092af0. It copies 16 KiB from the uncached cartridge alias 0xb0080000, writes the first 16 pointers to 0x80043ea0, supplies the two debug buffers at 0x800e78f0 and 0x800e33a8, writes back D-cache and invalidates I-cache.

The table order is CreateManager, GetVersion, SetSregs, SetNotification, Dial, Answer, Read, Write, HangUp, Destroy, Flush, NoticePreNMI, GetSregs, GetPhase, GetRate and IsAlive. All use the tom prefix. The data exports are __tom_debugInfo and __dp_pdbg.

Replacing just the loader left the splash screen stuck. At frame 700 the saved thread 32 exception PC was 0x80016da8, BadVAddr 0x18. The resolver expected an ELF section record through the null pointer at 0x80092b4c. The overlay at disk 0x393c14 still requests asicPulseEnd via 0x393bcc. The caller tolerates a missing symbol. The patch returns zero from 0x80016e34 because this flat build supplies its own TOM table and no dynamic symbol metadata. This affects all subsequent calls to that resolver and is specific to this disk revision.

## PI and USB

Reference [SummerCart64 firmware a1e7996](https://github.com/Polprzewodnikowy/SummerCart64/tree/a1e7996d2cbece686820a5c785029c68514f17b0/docs), especially 01_memory_map, 02_n64_commands and 03_usb_interface. The replacement serializes PI with the game's routines at 0x8002f794 and 0x8002f800. The key register is 0x1fff0010. Check SCv2 at 0x1fff000c. M queues a write from BRAM, U polls the write state, u polls incoming type and length, and m acknowledges and receives. The status register is 0x1fff0000. Check busy bit 31 and error bit 30 separately.

| Direction | Envelope | Payload |
| --- | --- | --- |
| Cart to host | PKTU, big-endian 36, 0x50000020 | 1e 1e and 30-byte D7 cell |
| Host to cart | CMDU, big-endian 80, big-endian 32 | 30-byte reply and echoed 16-bit sequence |

Both envelopes are 44 bytes. The 18-byte serial payload preserves the existing mux and peer semantics. Each request waits for its response. This favors direct comparison over throughput. Ares simulates a synchronous device. Poll counts include empty transactions and do not predict physical bandwidth. No SC64 hardware was connected.

## Browser, HTTP and localization

The dummy lab uses CHAP-shaped test exchanges, IPCP and an isolated DNS A response for the historical hostname. Registration POSTs GetCommunicationConfig, which needs RC=0 plus matching MYAPCODE, AP and APTEL data. The second dial POSTs CheckMember, then GETs /v/BR00011/index.html. The optional gateway maps search and article requests to [FrogFind](https://github.com/ActionRetro/FrogFind/tree/d70edb9f2e6c098db3f44943cd671ddcf3088ff9) using /?q= and /read.php?a=. Local fixtures supplied the successful upstream responses. Live public access remains unverified.

The registration UI contains inline Shift-JIS HTML around 0x2251df, with submit values around 0x2262c2. A separate IPS replaces 106 byte ranges with padded ASCII. Registration was visually verified. Translated text changes pointer targets. Mapping remaining menus, graphics and text entry requires further work. Do not use the Japanese pad recording as a translation test.
