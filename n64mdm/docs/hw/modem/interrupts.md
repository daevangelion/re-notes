# N64 Modem ASIC Interrupts

This document details the interrupt system of the N64 Modem ASIC, based on reverse-engineered interrupt handlers and register usage.

## Interrupt Sources

### ASIC Interrupts
Triggered by changes in the main control register (0x0FFD00C0) and hardware events.

| Bit | Trigger Condition | Handler | Description |
|-----|-------------------|---------|-------------|
| 16 | SIGNAL bit set | asicInterruptHandler | General signal/interrupt, may trigger CART interrupts |
| 18 | Unknown condition | asicInterruptHandler | Used for status changes or data events |
| 23 | Unknown condition | asicInterruptHandler | Possibly timer or DMA completion |

### PI Interrupts
Coordinated with Peripheral Interface for data transfer synchronization.

| Handler | Trigger | Description |
|---------|---------|-------------|
| asicPiHandler | PI DMA completion | Handles data transfer coordination between ASIC and PI bus |

## Interrupt Handler Behavior

### asicInterruptHandler
Main interrupt service routine for ASIC events.

**Processing Logic:**
1. Check SIGNAL bit (16) for general interrupts
2. Check bit 18 for status changes
3. Check bit 23 for additional conditions
4. Handle data ready notifications
5. Process timer expirations
6. Manage status changes (ring detection, connection state)

**Key Events Handled:**
- Data buffer ready for processing
- Timer timeouts for dialing/answering
- Hardware status changes
- Ring detection
- Connection establishment/teardown

### asicPiHandler
PI-specific interrupt handler.

**Processing Logic:**
1. Coordinate with PI DMA operations
2. Synchronize data transfers between ASIC and system memory
3. Handle bulk data I/O completion

## Interrupt Masking and Flags

### Interrupt Mask (IM - bit 17)
Controls which interrupts are enabled:
- 0: Interrupt disabled
- 1: Interrupt enabled

### Interrupt Flags (IF - bits 19-21)
3-bit field indicating pending interrupts:
- Bit 19: Data ready flag
- Bit 20: Timer flag
- Bit 21: Status change flag

## Hardware Interrupt Flow

1. **Event Occurs**: Hardware condition triggers (e.g., data received, timer expires)
2. **Register Update**: ASIC sets appropriate bits in control register
3. **Interrupt Asserted**: If IM allows, interrupt signal sent to CPU
4. **ISR Called**: asicInterruptHandler or asicPiHandler executes
5. **Processing**: Handler clears flags, processes event, updates state
6. **Return**: Control returns to main program

## Implementation Notes

### Interrupt Priority
- ASIC interrupts have higher priority than PI interrupts
- Critical events (reset, errors) may preempt normal processing

### Race Conditions
- Register access must be atomic to prevent race conditions
- Interrupt flags should be cleared after processing

### Timing Considerations
- Interrupt latency affects real-time performance
