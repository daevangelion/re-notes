# Binary Analysis of modem_elf2.bin

## Program Information
- **Name**: modem_elf2.bin
- **Architecture**: MIPS (big-endian, 32-bit addresses, 64-bit registers)
- **Image Base**: 0x00010000
- **Function Count**: 772
- **Description**: N64 software modem firmware implementing V.34, V.42bis, DTMF, pulse dialing, with ASIC hardware interface and OS integration.

## Key Components

### Modem Protocols
- **V.34**: Full implementation in `v34_modem_main`, handles phases P2/P3, data flow, retrain, rate negotiation.
- **V.42/V.42bis**: Compression/decompression, error correction, HDLC framing.
- **Dialing**: DTMF (`Dtmf*` functions) and pulse (`Pulse*` functions) dialing support.
- **Data Pump**: `Dp*` functions for data processing, modulation/demodulation.

### Hardware Interface (ASIC)
- **Initialization**: `asicStart` sets up DMA, interrupts, registers, PI handlers.
- **Control**: Register access (`asicCtrlReg*`), relay control, timer setup.
- **Data Exchange**: `asicDataExchange` for hardware I/O.
- **Interrupts**: `asicInterruptHandler`, `asicPiHandler` for event handling.

### OS Integration
- **Threading**: `tomManager` as main thread, handles requests via message queues.
- **IPC**: `Ipc*` functions for inter-process communication.
- **Synchronization**: Locks, timers, message queues.
- **OS Stubs**: Imports N64 OS functions (osSendMesg, osRecvMesg, etc.) for threading, memory, I/O.

### Main Entry Points
- `tomCreateManager`: Initializes all subsystems (IPC, dialing, ASIC, data pump), starts manager thread.
- `tomManager`: Main loop processing dial/answer/read/write requests.
- `CallControl*`: High-level API for modem operations.

## Function Categories
- **Initialization**: tomCreateManager, asicStart, IpcStart, DtmfStart, PulseStart, DpStart
- **Data I/O**: CallControlDataExchange, asicDataExchange, IpcRead/IpcWrite, DpDataExchange
- **Control**: Dialing functions, timer management, state machines
- **Utilities**: Signal processing (waves, filters), CRC, scrambling
- **OS Stubs**: N64 OS functions (threading, memory, messaging)

## Exports
772 functions exported, including all modem APIs and internal functions. Key exports: tomCreateManager, CallControlStart, v34_modem_main, asicStart, etc.

## Imports
38 OS functions imported, all external N64 OS calls for hardware access, threading, messaging.

## Classes
30 switch data structures (switchD_*) for state machines and lookup tables.

## ELF Loading Context
This binary is loaded by the driver framework (`driver_framework.c`) which uses `elf_loader.c` to load the ELF file, resolve symbols, and provide the modem API to applications.

## ELF Extraction and Distribution
The original `modem.bin` contains three ELF binaries that can be extracted and rebuilt:

```bash
make unpack_elves  # Extract modem.elf1.bin, modem.elf2.bin, modem.elf3.bin
make compare       # Compare extracted ELF with rebuilt modem_lib.o
make dist          # Build new dist/modem.bin with rebuilt ELF at correct offsets
make compare_dist  # Compare original and rebuilt modem.bin files
```

The `dist` target creates a new `modem.bin` with:
- Original N64 header (first 64 bytes)
- Rebuilt `modem_lib.o` at offset 0x40 (replaces original primary ELF)
- Original secondary/tertiary ELFs preserved for compatibility

This allows testing the reverse-engineered modem implementation in the same ROM format as the original N64DD modem cartridge.

## Complete Workflow
1. **Extract**: `make unpack_elves` - Extract original ELFs from modem.bin
2. **Compare**: `make compare` - Compare original vs rebuilt code
3. **Rebuild**: `make dist` - Create new modem.bin with rebuilt ELF
4. **Verify**: `make compare_dist` - Confirm structure matches original

The rebuilt `dist/modem.bin` can be used with N64 emulators or development hardware to test the reverse-engineered modem framework.

## Framework Design Implications
The reverse-engineered architecture reveals a robust, modular design that can be generalized for other communication devices. The async message-passing system, state machine, and hardware abstraction layers provide a solid foundation for a generic driver framework (see `docs/driver_framework_design.md`).

## Security Notes
- No obvious malicious code; implements standard modem protocols.
- Hardware access via ASIC; potential for DoS if misused.
- No secrets or keys in binary.

## Related Documentation
- `docs/driver_framework_design.md`: Generic driver framework design for multiple device types
- `docs/summercart64_usb_driver.md`: Complete SummerCart64 USB driver implementation with PPPD integration
- `docs/queue_analysis.md`: Comprehensive analysis of all message queues and their usage
- `docs/event_messages.md`: Complete catalog of event messages and state machine
- `docs/interrupt_handlers.md`: ASIC interrupt handling system analysis
- `docs/public_api.md`: Detailed public API function specifications
- `docs/private_functions.md`: Internal implementation functions
- `docs/os_imports.md`: External OS function dependencies