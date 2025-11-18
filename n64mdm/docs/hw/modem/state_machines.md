# N64 Modem State Machines

This document details the state machines implemented in the N64 Modem ASIC, based on reverse-engineered code.

## V.34 Phase 2 Training State Machines

### Caller State Machine (CallerStateMachine)
**Location**: 000207ec

**States**:
- **0**: Initial - INFO_receive, AB_receive, detect signals
- **1**: AB transmit - AB_transmit, INFO_receive
- **2**: INFO transmit - INFO_transmit, AB_receive
- **3**: Rate negotiation - AB_transmit, AB_receive, L_transmit
- **4**: L transmit/receive - L_transmit, AB_receive, L_receive
- **5**: L receive - L_receive, AB_receive
- **6**: L transmit - L_transmit, AB_receive
- **7**: L transmit loop - L_transmit, AB_receive
- **8**: L transmit/receive - L_transmit, AB_receive, L_receive
- **9-10**: AB transmit/receive - AB_transmit, AB_receive
- **11-15**: INFO/AB exchange - INFO_transmit, INFO_receive, AB_transmit
- **16-18**: AB transmit/receive - AB_transmit, AB_receive
- **19**: INFO transmit - INFO_transmit, AB_receive
- **20-21**: AB transmit/receive - AB_transmit, AB_receive
- **22**: AB transmit - AB_transmit, AB_receive
- **23**: INFO transmit - INFO_transmit, AB_receive
- **24**: INFO receive - INFO_receive, INFO_transmit
- **25-28**: INFO/AB exchange - INFO_receive, INFO_transmit, AB_transmit
- **29-31**: AB receive - AB_receive, INFO_receive

**Transitions**: Based on received signals, timeouts, detection results. Moves through probing → rate negotiation → data phase.

### Answerer State Machine (AnswerStateMachine)
**Location**: 0001fa70

**States**: Symmetric to caller with 32 states handling response to caller signals.

**Key Differences**:
- Responds to caller probes instead of initiating
- Different timing and detection thresholds
- Handles incoming call setup

## V.34 Phase 3/4 State Machines

### Receiver State Machine (rx_phase_3_4)
**Location**: 00030534

**States** (for both caller and answerer):
- **0**: S/S detection, AGC setup
- **1-4**: TRN sequence exchange, rate negotiation
- **5-8**: MP/E detection, echo cancellation
- **9-15**: Data phase transitions

**Transitions**: Based on S/S patterns, TRN sequences, MP/E signals.

### Transmitter State Machine (tx_phase_3_4)
**Location**: 00032080

**States**:
- **0-8**: Training sequences, scrambling setup
- **9-11**: Rate negotiation, precoder setup
- **12+**: Data transmission with adaptive parameters

**Transitions**: Based on phase completion, SNR measurements, rate decisions.

## V.42 LAPM State Machine

### Manager State Machine (manager)
**Location**: 0003c890

**States** (implicit):
- **Idle**: No active timers
- **T401 Running**: Retransmission timer active
- **T403 Running**: XID negotiation timer
- **Recovery**: After timeout, retransmitting
- **Busy**: Remote busy, flow control

**Transitions**: Timer expirations, frame acknowledgments, busy signals.

### Frame Transmission State Machine
**Location**: transmit_frame

**States**:
- **I-frame**: Information data
- **S-frame**: Supervisory (RR, RNR, REJ, SREJ)
- **U-frame**: Unnumbered (SABME, DISC, UA, DM, FRMR)

**Transitions**: Based on frame type selection, protocol state.

## Dialing State Machines

### Call Control State Machine (do_data_exchange)
**States**:
- **1**: Idle
- **2-3**: Tone detection
- **4**: DTMF dialing
- **5**: Answering
- **6**: Pause

**Transitions**: Based on dialing progress, timeouts.

### Phone Number Parser (get_and_start_dialing_next_char)
**States**: Parses dial string, handles special characters (W, P, T, ,).

## Implementation Details

### State Variables
- **Global State**: Stored in ASIC registers and software variables
- **Timers**: Hardware and software timers for timeouts
- **Flags**: Status flags for conditions and events

### State Persistence
- **Hardware State**: Maintained in ASIC registers
- **Software State**: Managed by state machine functions
- **Synchronization**: Interrupt-driven updates

### Error Handling
- **Timeouts**: Automatic fallback on no response
- **Invalid States**: Reset to known good state
- **Recovery**: Retrain or renegotiate on errors

### Performance Considerations
- **State Transitions**: Minimal latency for real-time operation
- **Memory Usage**: Efficient state storage
