# N64 Modem ASIC Core Functionality

This document describes the core functionality of the N64 Modem ASIC, based on reverse-engineered hardware control functions.

## ASIC Architecture Overview

The ASIC is a specialized modem processor that handles:
- Analog/digital signal conversion
- Modulation/demodulation (V.34, V.32bis, etc.)
- Protocol processing (V.42, V.42bis)
- Hardware control (relays, timers, interrupts)

## Core Control Functions

### Initialization and Control
- **asicStart()**: Initializes ASIC hardware, sets up DMA, interrupts, registers
- **asicInit()**: Performs secondary initialization after start
- **asicDestroy()**: Cleans up ASIC resources and shuts down hardware

### Register Management
- **asicCtrlRegRead()**: Reads main control register
- **asicCtrlRegWrite(value)**: Writes to main control register
- **asicCtrlRegSetIM(value)**: Sets interrupt mask
- **asicCtrlRegSetIF(value)**: Sets interrupt flags
- **asicCtrlRegSetRI(value)**: Sets ring indicator
- **asicCtrlRegSetRE(value)**: Sets receive enable (relay control)
- **asicCtrlRegSetPD(value)**: Sets power down mode
- **asicCtrlRegSetRS(value)**: Sets reset (clears all registers)

### Hardware Control
- **asicSeizeRelay()**: Seizes relay for line connection
- **asicReleaseRelay()**: Releases relay
- **asicSetTimer(value)**: Configures hardware timer
- **asicCheckDmaLen(length)**: Validates DMA transfer length

### Pulse Operations
- **asicPulseStart()**: Starts pulse dialing sequence
- **asicPulseEnd()**: Ends pulse dialing

### Data Operations
- **asicConnect()**: Establishes connection
- **asicDataExchange()**: Performs bidirectional data exchange
- **asicDisconnect()**: Terminates connection

### DMA Operations
- **asicSetDMAWriteNotifyParams(...)**: Configures DMA write notifications

## Interrupt Handling

### asicInterruptHandler
Main interrupt service routine handling:
- Data ready notifications
- Timer expirations
- Status changes (ring, connection state)
- DMA completions

### asicPiHandler
PI-specific interrupt handler for data transfer coordination.

## Hardware State Machine

The ASIC operates as a state machine controlled by register writes:

### Power States
- **Active**: Normal operation
- **Power Down**: Low power mode (PD bit set)
- **Reset**: All registers cleared (RS bit set)

### Connection States
- **Idle**: No connection
- **Seizing**: Relay activated (RE bit set)
- **Connected**: Data exchange active
- **Disconnecting**: Connection teardown

### Dialing States
- **Idle**: Ready for dialing
- **Pulse Dialing**: Relay pulsing for rotary dialing
- **Tone Dialing**: DTMF tone generation
- **Connected**: Call established

## Signal Processing

### Modulation/Demodulation
- Supports V.34 (up to 33.6kbps)
- V.32bis, V.32, V.22bis, V.22, V.21
- Automatic rate negotiation

### Error Correction
- V.42 LAPM protocol
- V.42bis data compression

### Signal Levels
- Configurable transmit/receive levels
- Automatic gain control (AGC)
- Echo cancellation

## Timing and Synchronization

### Timer System
- Hardware timer for timeouts
- Synchronization with system clock
- Precise timing for dialing sequences

### Clock Recovery
- PLL (Phase-Locked Loop) for carrier recovery
- Timing recovery for symbol synchronization

## Implementation Notes

### Register Access
- All control through bit-mapped registers
- Atomic operations required for thread safety
- Interrupt masking for critical sections

### DMA Integration
- Hardware-assisted bulk data transfer
- Interrupt-driven completion
- Buffer management for streaming data

### Power Management
- Power-down mode for energy conservation
- Wake-up on ring detection
- Automatic power control

### Error Recovery
- Hardware reset capability
- Timeout protection
