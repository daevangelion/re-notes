# State Machine Analysis of N64 Modem ELF

## Overview
The modem firmware implements several state machines for protocol handling, particularly in V.34 training and V.42 LAPM. These manage connection establishment, data transfer, and error recovery.

## 1. V.34 Caller State Machine (CallerStateMachine)
- **Location**: 000207ec
- **Purpose**: Handles V.34 Phase 2 training from caller side.
- **States** (approximate, based on switch cases):
  - 0: Initial - INFO_receive, AB_receive, transition to probing
  - 1: AB transmit - AB_transmit, INFO_receive
  - 2: INFO transmit - INFO_transmit, AB_receive
  - 3: Rate negotiation - AB_transmit, AB_receive, L_transmit
  - 4: L transmit/receive - L_transmit, AB_receive, L_receive
  - 5: L receive - L_receive, AB_receive
  - 6: L transmit - L_transmit, AB_receive
  - 7: L transmit loop - L_transmit, AB_receive
  - 8: L transmit/receive - L_transmit, AB_receive, L_receive
  - 9-10: AB transmit/receive - AB_transmit, AB_receive
  - 11-15: INFO/AB exchange - INFO_transmit, INFO_receive, AB_transmit
  - 16-18: AB transmit/receive - AB_transmit, AB_receive
  - 19: INFO transmit - INFO_transmit, AB_receive
  - 20-21: AB transmit/receive - AB_transmit, AB_receive
  - 22: AB transmit - AB_transmit, AB_receive
  - 23: INFO transmit - INFO_transmit, AB_receive
  - 24: INFO receive - INFO_receive, INFO_transmit
  - 25-28: INFO/AB exchange - INFO_receive, INFO_transmit, AB_transmit
  - 29-31: AB receive - AB_receive, INFO_receive
- **Transitions**: Based on received signals (INFO, AB, L), timeouts, and detection results. Moves through probing, rate negotiation, to data phase.
- **Outputs**: Calls transmit/receive functions, updates state, reports progress.

## 2. V.34 Answerer State Machine (AnswerStateMachine)
- **Location**: 0001fa70
- **Purpose**: Handles V.34 Phase 2 training from answerer side.
- **States** (approximate):
  - 0: Initial - INFO_receive, AB_receive
  - 1: AB transmit - AB_transmit, INFO_receive
  - 2: INFO transmit - INFO_transmit, INFO_receive, AB_receive
  - 3: AB transmit - AB_transmit, INFO_receive, AB_receive
  - 4: AB transmit/receive - AB_transmit, AB_receive, L_receive
  - 5: AB transmit - AB_transmit, INFO_receive, AB_receive
  - 6: AB transmit - AB_transmit, INFO_receive
  - 7: L transmit - L_transmit, AB_receive
  - 8: L transmit - L_transmit, AB_receive, L_receive
  - 9-10: AB transmit/receive - AB_transmit, AB_receive
  - 11: AB receive - AB_receive, L_receive
  - 12: L receive - L_receive, AB_receive
  - 13: AB transmit - AB_transmit, INFO_receive, AB_receive
  - 14: AB transmit - AB_transmit, INFO_receive
  - 15: AB transmit - AB_transmit
  - 16-18: AB transmit/receive - AB_transmit, AB_receive
  - 19: INFO transmit - INFO_transmit, AB_receive
  - 20-21: AB transmit/receive - AB_transmit, AB_receive
  - 22: AB transmit - AB_transmit, AB_receive
  - 23: INFO transmit - INFO_transmit, AB_receive
  - 24: INFO receive - INFO_receive, INFO_transmit
  - 25-28: INFO/AB exchange - INFO_receive, INFO_transmit, AB_transmit
  - 29-31: AB receive - AB_receive, INFO_receive
- **Transitions**: Similar to caller, responding to caller signals, negotiating rates.
- **Outputs**: Symmetric to caller state machine.

## 3. V.42 Manager State Machine (manager)
- **Location**: 0003c890
- **Purpose**: Manages V.42 LAPM protocol timers, retransmissions, and frame sequencing.
- **States**: Implicit in logic, based on timers and flags.
  - Idle: No timers active.
  - T401 running: Retransmission timer active, sends frames, handles acknowledgments.
  - T403 running: XID timer for parameter negotiation.
  - Recovery: After timeout, retransmits, increments counters.
  - Busy: Remote busy, adjusts transmission.
- **Transitions**: Based on timer expirations, frame receipts, busy states.
- **Outputs**: Sets tx_frame_number, handles retransmissions, updates counters.

## 4. V.34 Phase 3/4 State Machines
- **rx_phase_3_4**: Complex state machine for Phase 3/4 reception (states 0-8 for answerer, 0-6 for caller), handles S/S detection, TRN sequences, MP/E detection, rate negotiation.
- **tx_phase_3_4**: Transmission side, handles scrambling, rate determination, precoder coefficients, echo cancellation updates.

## 5. Dialing State Machines
- **do_data_exchange**: State-based dialing (1: idle, 2-3: tone detect, 4: DTMF, 5: answering, 6: pause).
- **get_and_start_dialing_next_char**: Parses phone number, selects DTMF/Pulse, handles special chars.

## Notes
- State machines are implemented as large switch statements with state variables.
- Transitions involve signal detection, timeouts, and protocol exchanges.
- V.34 state machines are complex with many states for training sequence.
- V.42 manager handles asynchronous events via timers and flags.</content>
<parameter name="filePath">docs/state_machine.md