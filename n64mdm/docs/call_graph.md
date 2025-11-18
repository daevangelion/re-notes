# Call Graph Analysis of N64 Modem ELF

## Overview
The program (modem ELF) has a hierarchical call graph centered on high-level API functions, with modular components for dialing, data exchange, hardware control, and IPC. Below is a structured summary of the key relationships.

## 1. CallControl Module (High-Level API)
- **Functions**: CallControlStart, CallControlReset, CallControlDial, CallControlEventNotify, CallControlDataExchange, CallControlDestroy
- **Call Graph**:
  - CallControlStart/Reset/Dial/EventNotify → do_dial, do_event_notify, do_data_exchange
  - CallControlDataExchange → do_data_exchange
  - **Direct Callees**:
    - do_dial → timer_set, create_cptd, bcopy
    - do_event_notify → get_and_start_dialing_next_char, timer_set, timer_is_expired, PulseEventNotify
    - do_data_exchange → detect_tone_with_timeout, get_and_start_dialing_next_char, timer_is_expired, IpcWrite, DtmfDataExchange, IpcRead

## 2. Dialing Modules (DTMF and Pulse)
- **DTMF Module**: DtmfStart, DtmfDial, DtmfDataExchange, DtmfDestroy → do_start, do_dial, do_data_exchange, do_destroy (DTMF-specific)
- **Pulse Module**: PulseStart, PulseDial, PulseEventNotify, PulseDestroy → do_start, do_dial, do_event_notify, do_destroy (Pulse-specific)
- **Interconnection**: Both invoked by get_and_start_dialing_next_char (from do_* functions) for protocol selection.

## 3. Core Logic and Utilities
- **Key Functions**: get_and_start_dialing_next_char → timer_set, create_cptd, PulseDial, DtmfDial
- detect_tone_with_timeout → timer_is_expired, cptd
- Timer functions, CPTD (tone detection), notch (filtering)

## 4. ASIC Module (Hardware Interface)
- **Functions**: asicStart, asicInit, asicDestroy, asicCtrlReg* (various), asicConnect, asicDataExchange, asicDisconnect, asicInterruptHandler, asicPiHandler
- **Call Graph**: asicStart → OS/hardware calls (DMA, interrupts, registers); interconnected via shared OS routines. Called by tomCreateManager and higher logic.

## 5. IPC Module (Inter-Process Communication)
- **Functions**: IpcStart, IpcOpen, IpcRead, IpcWrite, IpcFlush, IpcClose, IpcDestroy
- **Call Graph**: IpcStart → osCreateRegion; IpcRead/Write → OS messaging. Called by do_data_exchange and tomCreateManager.

## 6. V.34 Modem Module (Data Pump)
- **Functions**: v34_modem_main, P2_main, INFO_transmit, INFO_receive, AB_transmit, AB_receive, L_transmit, L_receive, CallerStateMachine, AnswerStateMachine, transmit_data, receive_data, rx_phase_3_4, tx_phase_3_4, various Init_* functions
- **Call Graph**:
  - v34_modem_main → P2_main, CallerStateMachine/AnswerStateMachine, transmit/receive functions
  - P2_main → CallerStateMachine, AnswerStateMachine
  - State Machines → INFO_transmit/receive, AB_transmit/receive, L_transmit/receive, Init_* functions
  - Transmit/Receive → P2_mod_sym_2_samp, P2_resampling, P2_channel_filter, etc.
  - transmit_data/receive_data → scrambling, parsing, mapping, encoding, decoding, etc.
  - rx_phase_3_4/tx_phase_3_4 → training sequences, symbol detection, rate negotiation, echo cancellation
- **Interconnection**: Called by DpDataExchange in data pump.

## 7. V.42/V.42bis Protocol Module
- **Functions**: v42, scm_main, transmit_frame, tx_information, rr, rej, rnr, sabme, ua, disc, manager, v42bis, v42bis_coder, v42bis_decoder, search_dictionary, add_node_coder, various frame handlers
- **Call Graph**:
  - v42 → transmit_frame, manager, rx_flow_control, tx_flow_control, establishment_procedure
  - transmit_frame → tx_information, tx_supervisory, tx_unnumbered, etc.
  - manager → timer management, retransmissions, frame sequencing
  - Frame handlers (rr, rej, etc.) → state updates, acknowledgments
  - v42bis → v42bis_coder, v42bis_decoder, search_dictionary, add_node_coder, etc.
  - v42bis_coder → dictionary operations, codeword generation
  - v42bis_decoder → compressed mode processing, transparent mode
  - search_dictionary → dictionary search for compression
  - add_node_coder → dictionary node addition
- **Interconnection**: Called by DpDataExchange, integrates with V.42bis coder/decoder.

## 8. OS Interface Module
- **Functions**: osCreateThread, osStartThread, osDestroyThread, osSendMesg, osRecvMesg, osJamMesg, osSetTimer, osGetTime, osMalloc, osFree, osEPiStartDma, osEPiReadIo, osEPiWriteIo, __osSetPIIntrRoutine, __osDisableInt, __osRestoreInt, bzero, bcopy, bcmp, sins, __sinf, __cosf, etc.
- **Call Graph**: Used throughout the driver for threading (tomManager), messaging (IPC, command queues), memory management, I/O (ASIC hardware), interrupts, and math utilities.
- **Interconnection**: Provides system services to all modules; e.g., ASIC functions call osEPi* for hardware access, IPC uses osSendMesg/osRecvMesg.

## 9. Other Components
- **Lock Module**: LockInit, LockGet, LockRelease → Synchronization, called by various modules.
- **Notification Handlers**: intHandleSendMesg, intHandleRecvMesg, HANDLE_EEP, do_os_retrace_notify_request, do_swmodem_hw_*_notify_request → Event handling, tied to ASIC/OS.
- **Wave Functions**: set_sin_wave, get_sin_wave, set_pulse_wave, get_pulse_wave → Signal utilities.
- **Signal Processing**: four1, realft, window → FFT and windowing, used by L_receive and other signal analysis.

## Hierarchical Summary
- **Entry Points**: CallControl* functions.
- **Core Logic**: do_* functions, get_and_start_dialing_next_char, detect_tone_with_timeout.
- **Modules**: DTMF, Pulse, CPTD, Timer.
- **Hardware/OS**: ASIC, IPC, Lock, Notifications.
- **Flow**: API → Core Logic → Modules/Hardware. Initialized by tomCreateManager. Data flow involves IPC + dialing + ASIC. No cycles; top-down with shared utilities.