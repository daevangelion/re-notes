# N64 Modem Private/Internal Functions

This document describes the internal implementation functions within the modem ELF binary. These are not part of the public API and are used internally by the modem firmware.

## ASIC Functions

Hardware interface functions for the ASIC modem chip.

### asicStart
- **Address**: 000122d0
- **Description**: Initializes the ASIC hardware interface, sets up DMA, interrupts, and registers for modem operation.
- **Classification**: Initialization
- **Suggested Rename**: AsicInitialize

### asicInit
- **Address**: 000128c8
- **Description**: Performs secondary initialization of ASIC components after start.
- **Classification**: Initialization
- **Suggested Rename**: AsicSetup

### asicDestroy
- **Address**: 0001298c
- **Description**: Cleans up ASIC resources and shuts down hardware interface.
- **Classification**: Initialization
- **Suggested Rename**: AsicShutdown

### asicCtrlRegSetIM
- **Address**: 00012a88
- **Description**: Sets interrupt mask in ASIC control register.
- **Classification**: Control/Sync
- **Suggested Rename**: AsicSetInterruptMask

### asicCtrlRegSetIF
- **Address**: 00012ad0
- **Description**: Sets interrupt flags in ASIC control register.
- **Classification**: Control/Sync
- **Suggested Rename**: AsicSetInterruptFlags

### asicCtrlRegSetRI
- **Address**: 00012b48
- **Description**: Sets ring indicator in ASIC control register.
- **Classification**: Control/Sync
- **Suggested Rename**: AsicSetRingIndicator

### asicCtrlRegSetRE
- **Address**: 00012b90
- **Description**: Sets receive enable in ASIC control register.
- **Classification**: Control/Sync
- **Suggested Rename**: AsicSetReceiveEnable

### asicCtrlRegSetPD
- **Address**: 00012bd8
- **Description**: Sets power down mode in ASIC control register.
- **Classification**: Control/Sync
- **Suggested Rename**: AsicSetPowerDown

### asicCtrlRegSetRS
- **Address**: 00012c20
- **Description**: Sets reset signal in ASIC control register.
- **Classification**: Control/Sync
- **Suggested Rename**: AsicSetReset

### asicCheckDmaLen
- **Address**: 00012c68
- **Description**: Checks DMA length for ASIC operations.
- **Classification**: Control/Sync
- **Suggested Rename**: AsicCheckDmaLength

### asicSetTimer
- **Address**: 00012cb4
- **Description**: Configures ASIC timer for timing operations.
- **Classification**: Control/Sync
- **Suggested Rename**: AsicConfigureTimer

### asicCtrlRegRead
- **Address**: 00012cf0
- **Description**: Reads value from ASIC control register.
- **Classification**: Control/Sync
- **Suggested Rename**: AsicReadControlRegister

### asicCtrlRegWrite
- **Address**: 00012d30
- **Description**: Writes value to ASIC control register.
- **Classification**: Control/Sync
- **Suggested Rename**: AsicWriteControlRegister

### asicSeizeRelay
- **Address**: 00012d68
- **Description**: Seizes relay for ASIC hardware control.
- **Classification**: Control/Sync
- **Suggested Rename**: AsicSeizeRelay

### asicReleaseRelay
- **Address**: 00012d8c
- **Description**: Releases relay for ASIC hardware control.
- **Classification**: Control/Sync
- **Suggested Rename**: AsicReleaseRelay

### asicPulseStart
- **Address**: 00012db4
- **Description**: Starts pulse operations on ASIC.
- **Classification**: Control/Sync
- **Suggested Rename**: AsicStartPulse

### asicPulseEnd
- **Address**: 00012e3c
- **Description**: Ends pulse operations on ASIC.
- **Classification**: Control/Sync
- **Suggested Rename**: AsicEndPulse

### asicSetDMAWriteNotifyParams
- **Address**: 00012ed4
- **Description**: Sets parameters for DMA write notifications.
- **Classification**: Control/Sync
- **Suggested Rename**: AsicSetDmaWriteNotifyParameters

### asicConnect
- **Address**: 00012f60
- **Description**: Establishes connection through ASIC hardware.
- **Classification**: Data I/O
- **Suggested Rename**: AsicEstablishConnection

### asicDataExchange
- **Address**: 00013034
- **Description**: Performs data exchange via ASIC interface.
- **Classification**: Data I/O
- **Suggested Rename**: AsicExchangeData

### asicDisconnect
- **Address**: 000132c8
- **Description**: Terminates ASIC hardware connection.
- **Classification**: Data I/O
- **Suggested Rename**: AsicTerminateConnection

### asicInterruptHandler
- **Address**: 000133b4
- **Description**: Handles ASIC hardware interrupts (data ready, timer, status changes). See `docs/interrupt_handlers.md` for detailed behavior.
- **Classification**: Interrupt Handling
- **Suggested Rename**: AsicHandleInterrupt

### asicPiHandler
- **Address**: 000135c4
- **Description**: Handles PI interrupts for data transfer coordination. See `docs/interrupt_handlers.md` for detailed behavior.
- **Classification**: Interrupt Handling
- **Suggested Rename**: AsicHandlePiInterrupt

## IPC Functions

Inter-process communication functions.

### IpcStart
- **Address**: 000139f0
- **Description**: Initializes IPC communication system.
- **Classification**: Initialization
- **Suggested Rename**: IpcInitialize

### IpcOpen
- **Address**: 00013a3c
- **Description**: Opens IPC channel for communication.
- **Classification**: Initialization
- **Suggested Rename**: IpcOpenChannel

### IpcRead
- **Address**: 00013b04
- **Description**: Reads data from IPC channel.
- **Classification**: Data I/O
- **Suggested Rename**: IpcReceiveData

### IpcWrite
- **Address**: 00013c40
- **Description**: Writes data to IPC channel.
- **Classification**: Data I/O
- **Suggested Rename**: IpcSendData

### IpcFlush
- **Address**: 00013d68
- **Description**: Flushes IPC buffers.
- **Classification**: Control/Sync
- **Suggested Rename**: IpcFlushBuffers

### IpcClose
- **Address**: 00014064
- **Description**: Closes IPC channel.
- **Classification**: Initialization
- **Suggested Rename**: IpcCloseChannel

### IpcDestroy
- **Address**: 000140dc
- **Description**: Destroys IPC system.
- **Classification**: Initialization
- **Suggested Rename**: IpcShutdown

## DTMF Functions

Dual-tone multi-frequency dialing functions.

### DtmfStart
- **Address**: 000120f4
- **Description**: Initializes DTMF dialing system.
- **Classification**: Initialization
- **Suggested Rename**: DtmfInitialize

### DtmfDial
- **Address**: 0001211c
- **Description**: Performs DTMF dialing sequence.
- **Classification**: Control/Sync
- **Suggested Rename**: DtmfPerformDialing

### DtmfDataExchange
- **Address**: 000121f0
- **Description**: Handles data exchange during DTMF operation.
- **Classification**: Data I/O
- **Suggested Rename**: DtmfExchangeData

### DtmfDestroy
- **Address**: 000122a0
- **Description**: Cleans up DTMF resources.
- **Classification**: Initialization
- **Suggested Rename**: DtmfShutdown

## Pulse Functions

Pulse dialing functions.

### PulseStart
- **Address**: 00014578
- **Description**: Initializes pulse dialing system.
- **Classification**: Initialization
- **Suggested Rename**: PulseInitialize

### PulseDial
- **Address**: 00014630
- **Description**: Performs pulse dialing sequence.
- **Classification**: Control/Sync
- **Suggested Rename**: PulsePerformDialing

### PulseEventNotify
- **Address**: 000146e8
- **Description**: Handles events during pulse dialing.
- **Classification**: Control/Sync
- **Suggested Rename**: PulseHandleEvents

### PulseDestroy
- **Address**: 00014790
- **Description**: Cleans up pulse dialing resources.
- **Classification**: Initialization
- **Suggested Rename**: PulseShutdown

## Dialing Functions

General dialing state machine and data exchange functions.

### do_data_exchange
- **Address**: 000101f0
- **Description**: Main dialing data exchange function that handles different dialing states (tone detection, DTMF, pulse, answering).
- **Classification**: Data I/O
- **Suggested Rename**: DoDataExchange

### do_event_notify
- **Address**: 000105c4
- **Description**: Handles dialing events and notifications.
- **Classification**: Control/Sync
- **Suggested Rename**: DoEventNotify

### do_dial
- **Address**: 00010764
- **Description**: Initiates dialing sequence.
- **Classification**: Control/Sync
- **Suggested Rename**: DoDial

## V.34 Modem Functions

V.34 protocol implementation functions.

### v34_modem_main
- **Address**: 0001a898
- **Description**: Main V.34 modem state machine and data processing.
- **Classification**: Control/Sync
- **Suggested Rename**: V34ModemMain

### v34_set_default_configs
- **Address**: 00019a60
- **Description**: Sets default V.34 configuration.
- **Classification**: Initialization
- **Suggested Rename**: V34SetDefaultConfigs

### v34_init
- **Address**: 00019ebc
- **Description**: Initializes V.34 modem.
- **Classification**: Initialization
- **Suggested Rename**: V34Initialize

### P2_main
- **Address**: 0001c3a0
- **Description**: Main V.34 Phase 2 processing loop, handles training and probing for both caller and answerer modes.
- **Classification**: Control/Sync
- **Suggested Rename**: V34Phase2Main

### INFO_transmit
- **Address**: 0001b3bc
- **Description**: Transmits INFO sequences during V.34 Phase 2 training, generating modulated symbols for probing.
- **Classification**: Data I/O
- **Suggested Rename**: V34InfoTransmit

### CallerStateMachine
- **Address**: 000207ec
- **Description**: State machine for V.34 caller side Phase 2 training, handling probing, INFO exchange, and rate negotiation.
- **Classification**: Control/Sync
- **Suggested Rename**: V34CallerStateMachine

### AnswerStateMachine
- **Address**: 0001fa70
- **Description**: State machine for V.34 answerer side Phase 2 training, handling response to probing, INFO exchange, and rate negotiation.
- **Classification**: Control/Sync
- **Suggested Rename**: V34AnswerStateMachine

### AB_transmit
- **Address**: 0001c524
- **Description**: Transmits V.34 AB (Alternate Binary) signals during Phase 2 training.
- **Classification**: Data I/O
- **Suggested Rename**: V34AbTransmit

### L_transmit
- **Address**: 0001cecc
- **Description**: Transmits V.34 L (Line) signals, generating complex waveforms for training.
- **Classification**: Data I/O
- **Suggested Rename**: V34LTransmit

### AB_receive
- **Address**: 0001c644
- **Description**: Receives V.34 AB (Alternate Binary) signals, performing correlations and tone detection.
- **Classification**: Data I/O
- **Suggested Rename**: V34AbReceive

### L_receive
- **Address**: 0001d4c0
- **Description**: Receives V.34 L (Line) signals, performing FFT analysis and signal/noise power estimation.
- **Classification**: Data I/O
- **Suggested Rename**: V34LReceive

### Init_info_receive_at_start_of_phase2
- **Address**: 0001bf88
- **Description**: Initializes INFO receive state at start of V.34 Phase 2.
- **Classification**: Initialization
- **Suggested Rename**: V34InitInfoReceivePhase2

### Init_INFO_receive
- **Address**: 0001bf90
- **Description**: Initializes INFO receive components including resampling and mixer for V.34.
- **Classification**: Initialization
- **Suggested Rename**: V34InitInfoReceive

### INFO_receive
- **Address**: 0001c084
- **Description**: Receives INFO signals in V.34, performing resampling, detection, and bit processing.
- **Classification**: Data I/O
- **Suggested Rename**: V34InfoReceive

### transmit_data
- **Address**: 00025014
- **Description**: V.34 data transmission, handles scrambling, parsing, mapping, encoding, and modulation.
- **Classification**: Data I/O
- **Suggested Rename**: V34TransmitData

### receive_data
- **Address**: 000255f0
- **Description**: V.34 data reception, handles demodulation, decoding, descrambling, and error estimation.
- **Classification**: Data I/O
- **Suggested Rename**: V34ReceiveData

### rx_phase_3_4
- **Address**: 00030534
- **Description**: V.34 Phase 3/4 reception state machine, handles training sequences, symbol detection, and rate negotiation.
- **Classification**: Control/Sync
- **Suggested Rename**: V34RxPhase34

### tx_phase_3_4
- **Address**: 00032080
- **Description**: V.34 Phase 3/4 transmission, handles scrambling, rate negotiation, and echo cancellation.
- **Classification**: Control/Sync
- **Suggested Rename**: V34TxPhase34

## Data Pump Functions

Modulation/demodulation functions.

### DpStart
- **Address**: 000496b0
- **Description**: Initializes data pump for modulation/demodulation.
- **Classification**: Initialization
- **Suggested Rename**: DataPumpInitialize

### DpDataExchange
- **Address**: 00049aa0
- **Description**: Main data pump processing loop, handles IPC I/O, V.34/V.8/V.42 protocol processing, tone detection, and data modulation/demodulation.
- **Classification**: Data I/O
- **Suggested Rename**: DataPumpExchangeData

### DpClose
- **Address**: 0004a358
- **Description**: Closes data pump.
- **Classification**: Initialization
- **Suggested Rename**: DataPumpClose

### DpDestroy
- **Address**: 0004a378
- **Description**: Destroys data pump resources.
- **Classification**: Initialization
- **Suggested Rename**: DataPumpShutdown

## V.42/V.42bis Functions

Error correction and compression functions.

### scm_main
- **Address**: 0003a6c0
- **Description**: Main V.42 state machine.
- **Classification**: Control/Sync
- **Suggested Rename**: ScmMain

### v42
- **Address**: 0003c240
- **Description**: Main V.42 LAPM protocol state machine, handles connection establishment, data flow, and frame management.
- **Classification**: Control/Sync
- **Suggested Rename**: V42Protocol

### transmit_frame
- **Address**: 0003eb84
- **Description**: Transmits V.42 frames based on frame type (information, supervisory, unnumbered, etc.).
- **Classification**: Data I/O
- **Suggested Rename**: V42TransmitFrame

### manager
- **Address**: 0003c890
- **Description**: V.42 protocol manager, handles timers, retransmissions, and frame sequencing.
- **Classification**: Control/Sync
- **Suggested Rename**: V42Manager

### tx_information
- **Address**: 0003ec98
- **Description**: Transmits V.42 information frames, handling data packets and retransmissions.
- **Classification**: Data I/O
- **Suggested Rename**: V42TxInformation

### rr
- **Address**: 0003e720
- **Description**: Handles V.42 RR (Receive Ready) frames, managing flow control and acknowledgments.
- **Classification**: Control/Sync
- **Suggested Rename**: V42Rr

### rej
- **Address**: 0003e848
- **Description**: Handles V.42 REJ (Reject) frames, managing retransmissions and error recovery.
- **Classification**: Control/Sync
- **Suggested Rename**: V42Rej

### rnr
- **Address**: 0003e9e4
- **Description**: Handles V.42 RNR (Receive Not Ready) frames, managing remote busy state.
- **Classification**: Control/Sync
- **Suggested Rename**: V42Rnr

### sabme
- **Address**: 0003d740
- **Description**: Handles V.42 SABME (Set Asynchronous Balanced Mode Extended) frames, resetting protocol state.
- **Classification**: Control/Sync
- **Suggested Rename**: V42Sabme

### ua
- **Address**: 0003db44
- **Description**: Handles V.42 UA (Unnumbered Acknowledgment) frames, acknowledging commands and managing state transitions.
- **Classification**: Control/Sync
- **Suggested Rename**: V42Ua

### disc
- **Address**: 0003daf0
- **Description**: Handles V.42 DISC (Disconnect) frames, initiating disconnection.
- **Classification**: Control/Sync
- **Suggested Rename**: V42Disc

### v42bis
- **Address**: 000447b0
- **Description**: Main V.42bis compression/decompression loop, handles data flow and flushing.
- **Classification**: Data I/O
- **Suggested Rename**: V42BisMain

### v42bis_coder
- **Address**: 0004494c
- **Description**: V.42bis compression coder, processes input bytes and builds compressed output.
- **Classification**: Data I/O
- **Suggested Rename**: V42BisCoder

### v42bis_decoder
- **Address**: 00045200
- **Description**: V.42bis decompression decoder, processes compressed input and produces output.
- **Classification**: Data I/O
- **Suggested Rename**: V42BisDecoder

### search_dictionary
- **Address**: 00044eb8
- **Description**: Searches V.42bis compression dictionary for matching strings.
- **Classification**: Data I/O
- **Suggested Rename**: V42BisSearchDictionary

### add_node_coder
- **Address**: 00045048
- **Description**: Adds a new node to the V.42bis compression dictionary.
- **Classification**: Data I/O
- **Suggested Rename**: V42BisAddNodeCoder

### four1
- **Address**: 000195fc
- **Description**: FFT (Fast Fourier Transform) implementation for signal processing.
- **Classification**: Math/Signal
- **Suggested Rename**: FftFour1

### realft
- **Address**: 00019858
- **Description**: Real FFT implementation for signal processing.
- **Classification**: Math/Signal
- **Suggested Rename**: RealFft

### window
- **Address**: 00019550
- **Description**: Applies windowing function to data for FFT processing.
- **Classification**: Math/Signal
- **Suggested Rename**: WindowFunction

## OS Interface Functions

These are imported OS functions used by the modem driver for system services. They provide threading, messaging, memory management, I/O operations, and synchronization.

### osCreateThread
- **Address**: 000b8c44
- **Description**: Creates a new thread for concurrent execution.
- **Classification**: OS/Threading
- **Suggested Rename**: OsCreateThread

### osStartThread
- **Address**: 00080574
- **Description**: Starts execution of a created thread.
- **Classification**: OS/Threading
- **Suggested Rename**: OsStartThread

### osDestroyThread
- **Address**: 0007e440
- **Description**: Destroys a thread and frees resources.
- **Classification**: OS/Threading
- **Suggested Rename**: OsDestroyThread

### osYieldThread
- **Address**: 0007f84c
- **Description**: Yields control to other threads.
- **Classification**: OS/Threading
- **Suggested Rename**: OsYieldThread

### __osPopThread
- **Address**: 00088610
- **Description**: Internal thread scheduling function.
- **Classification**: OS/Threading
- **Suggested Rename**: OsPopThread

### __osEnqueueThread
- **Address**: 00093648
- **Description**: Enqueues a thread for scheduling.
- **Classification**: OS/Threading
- **Suggested Rename**: OsEnqueueThread

### osCreateMesgQueue
- **Address**: 000886fc
- **Description**: Creates a message queue for inter-thread communication.
- **Classification**: OS/Messaging
- **Suggested Rename**: OsCreateMessageQueue

### osSendMesg
- **Address**: 0007f668
- **Description**: Sends a message to a message queue.
- **Classification**: OS/Messaging
- **Suggested Rename**: OsSendMessage

### osRecvMesg
- **Address**: 0007ecbc
- **Description**: Receives a message from a message queue.
- **Classification**: OS/Messaging
- **Suggested Rename**: OsReceiveMessage

### osJamMesg
- **Address**: 000b40d4
- **Description**: Sends a message with priority (jams it to the front).
- **Classification**: OS/Messaging
- **Suggested Rename**: OsJamMessage

### osSetTimer
- **Address**: 000b8994
- **Description**: Sets a timer for delayed execution or timeouts.
- **Classification**: OS/Timing
- **Suggested Rename**: OsSetTimer

### osStopTimer
- **Address**: 00080514
- **Description**: Stops a running timer.
- **Classification**: OS/Timing
- **Suggested Rename**: OsStopTimer

### osGetTime
- **Address**: 00088700
- **Description**: Gets the current system time.
- **Classification**: OS/Timing
- **Suggested Rename**: OsGetTime

### osGetCount
- **Address**: 00080590
- **Description**: Gets the current CPU cycle count.
- **Classification**: OS/Timing
- **Suggested Rename**: OsGetCount

### osMalloc
- **Address**: 00088d98
- **Description**: Allocates memory from the heap.
- **Classification**: OS/Memory
- **Suggested Rename**: OsMalloc

### osFree
- **Address**: 00093650
- **Description**: Frees allocated memory.
- **Classification**: OS/Memory
- **Suggested Rename**: OsFree

### osCreateRegion
- **Address**: 00093330
- **Description**: Creates a memory region for allocation.
- **Classification**: OS/Memory
- **Suggested Rename**: OsCreateRegion

### osWritebackDCache
- **Address**: 000b8cbc
- **Description**: Writes back data cache to memory.
- **Classification**: OS/Cache
- **Suggested Rename**: OsWritebackDCache

### osWritebackDCacheAll
- **Address**: 0008870c
- **Description**: Writes back entire data cache.
- **Classification**: OS/Cache
- **Suggested Rename**: OsWritebackDCacheAll

### osInvalDCache
- **Address**: 00095334
- **Description**: Invalidates data cache.
- **Classification**: OS/Cache
- **Suggested Rename**: OsInvalidateDCache

### osVirtualToPhysical
- **Address**: 0007f830
- **Description**: Converts virtual address to physical address.
- **Classification**: OS/Memory
- **Suggested Rename**: OsVirtualToPhysical

### osEPiStartDma
- **Address**: 0007e1dc
- **Description**: Starts DMA transfer for PI (Peripheral Interface).
- **Classification**: OS/I/O
- **Suggested Rename**: OsPiStartDma

### __osEPiRawStartDma
- **Address**: 000b8554
- **Description**: Raw DMA start for PI.
- **Classification**: OS/I/O
- **Suggested Rename**: OsPiRawStartDma

### osEPiReadIo
- **Address**: 000805d4
- **Description**: Reads from PI I/O register.
- **Classification**: OS/I/O
- **Suggested Rename**: OsPiReadIo

### osEPiWriteIo
- **Address**: 000b9c5c
- **Description**: Writes to PI I/O register.
- **Classification**: OS/I/O
- **Suggested Rename**: OsPiWriteIo

### __osEPiRawReadIo
- **Address**: 000b8584
- **Description**: Raw read from PI I/O.
- **Classification**: OS/I/O
- **Suggested Rename**: OsPiRawReadIo

### __osEPiRawWriteIo
- **Address**: 0009369c
- **Description**: Raw write to PI I/O.
- **Classification**: OS/I/O
- **Suggested Rename**: OsPiRawWriteIo

### __osSetPIIntrRoutine
- **Address**: 0007f468
- **Description**: Sets PI interrupt handler.
- **Classification**: OS/Interrupts
- **Suggested Rename**: OsSetPiInterruptRoutine

### __osSetHWIntrRoutine
- **Address**: 000892c8
- **Description**: Sets hardware interrupt handler.
- **Classification**: OS/Interrupts
- **Suggested Rename**: OsSetHwInterruptRoutine

### __osDisableInt
- **Address**: 000b4cc4
- **Description**: Disables interrupts.
- **Classification**: OS/Interrupts
- **Suggested Rename**: OsDisableInterrupts

### __osRestoreInt
- **Address**: 000892ac
- **Description**: Restores interrupt state.
- **Classification**: OS/Interrupts
- **Suggested Rename**: OsRestoreInterrupts

### bzero
- **Address**: 000805b0
- **Description**: Sets memory block to zero.
- **Classification**: OS/Memory
- **Suggested Rename**: Bzero

### bcopy
- **Address**: 000936e0
- **Description**: Copies memory block.
- **Classification**: OS/Memory
- **Suggested Rename**: Bcopy

### bcmp
- **Address**: 0007ecb8
- **Description**: Compares memory blocks.
- **Classification**: OS/Memory
- **Suggested Rename**: Bcmp

### sins
- **Address**: 00093364
- **Description**: Sine function for short integers.
- **Classification**: Math/Signal
- **Suggested Rename**: Sins

### __sinf
- **Address**: 00093698
- **Description**: Sine function for floats.
- **Classification**: Math/Signal
- **Suggested Rename**: Sinf

### __cosf
- **Address**: 000b8c80
- **Description**: Cosine function for floats.
- **Classification**: Math/Signal
- **Suggested Rename**: Cosf

### __udivdi3
- **Address**: 000805b8
- **Description**: Unsigned 64-bit division.
- **Classification**: Math/Utility
- **Suggested Rename**: Udivdi3

## Utility Functions

General utility and synchronization functions.

### timer_set
- **Address**: 00010dd0
- **Description**: Sets timer for operations.
- **Classification**: Control/Sync
- **Suggested Rename**: TimerSet

### timer_is_expired
- **Address**: 00010e0c
- **Description**: Checks if timer has expired.
- **Classification**: Control/Sync
- **Suggested Rename**: TimerIsExpired

### LockInit
- **Address**: 00014100
- **Description**: Initializes synchronization lock.
- **Classification**: Control/Sync
- **Suggested Rename**: LockInitialize

### LockGet
- **Address**: 00014120
- **Description**: Acquires lock.
- **Classification**: Control/Sync
- **Suggested Rename**: LockAcquire

### LockRelease
- **Address**: 00014144
- **Description**: Releases lock.
- **Classification**: Control/Sync
- **Suggested Rename**: LockRelease

## Signal Processing Functions

Mathematical and signal processing functions.

### four1
- **Address**: 000195fc
- **Description**: FFT implementation.
- **Classification**: Math/Signal
- **Suggested Rename**: FftFour1

### realft
- **Address**: 00019858
- **Description**: Real FFT.
- **Classification**: Math/Signal
- **Suggested Rename**: RealFft

### modem_main
- **Address**: 00029f4c
- **Description**: Core modem processing loop.
- **Classification**: Control/Sync
- **Suggested Rename**: ModemMainLoop

## Signal Generation Functions

Functions for generating audio signals (sine waves, pulse waves) used in dialing and testing.

### set_sin_wave
- **Address**: 00010000
- **Description**: Configures parameters for sine wave generation based on frequency and sample rate.
- **Classification**: Math/Signal
- **Suggested Rename**: SetSineWaveParameters

### get_sin_wave
- **Address**: 00010074
- **Description**: Generates the next sample of a sine wave using accumulated phase.
- **Classification**: Math/Signal
- **Suggested Rename**: GetSineWaveSample

### set_pulse_wave
- **Address**: 00010158
- **Description**: Configures parameters for pulse wave generation based on frequency and sample rate.
- **Classification**: Math/Signal
- **Suggested Rename**: SetPulseWaveParameters

### get_pulse_wave
- **Address**: 00010190
- **Description**: Generates the next sample of a pulse wave (square wave).
- **Classification**: Math/Signal
- **Suggested Rename**: GetPulseWaveSample