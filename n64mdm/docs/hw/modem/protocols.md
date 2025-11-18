# N64 Modem Communication Protocols

This document describes the communication protocols implemented in the N64 Modem ASIC, based on reverse-engineered protocol handlers.

## V.34 Modem Protocol

### Overview
V.34 is the primary high-speed modem protocol, supporting up to 33.6 kbps full-duplex operation.

### Phase 1: Startup
- **Handshake**: Initial connection establishment
- **Rate Negotiation**: Automatic speed selection
- **Signal Detection**: Carrier and tone detection

### Phase 2: Training
- **Probabilistic Training**: Exchange of training sequences
- **Equalizer Training**: Adaptive equalization setup
- **Echo Cancellation**: Line echo removal
- **Timing Recovery**: Symbol synchronization

### Phase 3: Data Transmission
- **Modulation**: QAM with adaptive constellations
- **Error Correction**: Trellis coding
- **Data Compression**: Optional V.42bis
- **Rate Renegotiation**: Dynamic speed adjustment

### Phase 4: Retrain/Fallback
- **Signal Quality Monitoring**: Continuous SNR assessment
- **Automatic Retrain**: Speed reduction on poor conditions
- **Fallback Procedures**: Graceful degradation

## V.42 Error Correction Protocol

### LAPM (Link Access Procedure for Modems)
- **Frame Structure**: HDLC-like framing with address, control, information fields
- **Windowing**: Selective repeat ARQ with k=15 window
- **Error Detection**: 16-bit CRC
- **Flow Control**: Based on window size and buffer availability

### Frame Types
- **I-frames**: Information frames for data transfer
- **S-frames**: Supervisory frames (RR, RNR, REJ, SREJ)
- **U-frames**: Unnumbered frames (SABME, DISC, UA, DM, FRMR)

### State Machine
- **Disconnected**: Initial state
- **Connecting**: SABME sent, awaiting UA
- **Connected**: Normal data transfer
- **Recovery**: Retransmission after errors
- **Disconnecting**: DISC sent, awaiting UA

## V.42bis Data Compression

### Lempel-Ziv Dictionary Compression
- **Dictionary Size**: 2048 entries
- **Codeword Size**: 9-12 bits adaptive
- **Transparent Mode**: Pass-through for incompressible data
- **Compressed Mode**: Dictionary-based encoding

### Algorithm Details
- **String Matching**: Longest match in dictionary
- **Dictionary Update**: Adaptive learning during compression
- **Escape Sequences**: Mode switching between transparent/compressed

## DTMF (Dual-Tone Multi-Frequency)

### Tone Generation
- **Frequencies**: 697/770/852/941 Hz (rows) × 1209/1336/1477/1633 Hz (columns)
- **Duration**: 100ms tone + 100ms silence
- **Levels**: -10 dBm per tone

### Detection
- **Goertzel Algorithm**: DFT-based tone detection
- **Thresholds**: Configurable detection levels
- **Validation**: Twist ratio checking

## Pulse Dialing

### Rotary Dialing Emulation
- **Pulse Rate**: 10 pulses per second
- **Inter-digit Pause**: 800ms
- **Make/Break Ratio**: 60:40
- **Relay Control**: Hardware relay pulsing

## Call Progress Tones

### Detection
- **Dial Tone**: 350+440 Hz continuous
- **Busy Tone**: 480+620 Hz, 0.5s on/off
- **Ringback**: 440+480 Hz, 2s on/4s off
- **Rejection**: 120+140 Hz warble

### Call Progress Tone Detector (CPTD)
- **Filter Bank**: Multiple bandpass filters
- **Energy Detection**: Power measurement in frequency bands
- **Pattern Recognition**: Tone sequence validation

## AT Command Set

### Basic Commands
- **ATD**: Dial number
- **ATA**: Answer call
- **ATH**: Hang up
- **ATZ**: Reset modem

### S-Registers
- **S0**: Auto-answer rings
- **S6**: Wait for dial tone
- **S7**: Wait for carrier
- **S8**: Pause after comma
- **S10**: Lost carrier disconnect delay

## Implementation Notes

### Protocol Stack
```
Application
    |
AT Commands
    |
Call Control
    |
V.42/V.42bis
    |
V.34 Modem
    |
ASIC Hardware
```

### State Synchronization
- **Software States**: Managed by state machines
- **Hardware States**: Controlled via ASIC registers
- **Synchronization**: Interrupt-driven updates

### Error Recovery
- **Automatic Retrain**: On signal degradation
- **Fallback**: Speed reduction
- **Reconnect**: After line drops

### Performance Optimization
- **Adaptive Algorithms**: Rate and constellation adjustment
- **Buffer Management**: Circular buffers for streaming
