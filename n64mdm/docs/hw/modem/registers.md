# N64 Modem ASIC Registers

This document describes the hardware registers of the N64 Modem ASIC, inferred from reverse-engineered software and external documentation.

## Register Map

### Main Control/Status Register (0x0FFD00C0)
32-bit register controlling ASIC operation.

| Bit | Name | Description | Access | Related Function |
|-----|------|-------------|--------|------------------|
| 16 | SIGNAL | Signal/interrupt trigger, may send CART interrupts | R/W | asicInterruptHandler |
| 17 | IM | Interrupt Mask | R/W | asicCtrlRegSetIM |
| 18 | ? | Unknown, used in interrupt handler | R/W | asicInterruptHandler |
| 19-21 | IF | Interrupt Flags (3 bits) | R/W | asicCtrlRegSetIF |
| 22 | RE | Receive Enable / Seize Relay | R/W | asicCtrlRegSetRE |
| 23 | ? | Unknown, used in interrupt handler | R/W | asicInterruptHandler |
| 24 | RI | Ring Indicator | R/W | asicCtrlRegSetRI |
| 26 | PD | Power Down / Pulse Dial | R/W | asicCtrlRegSetPD |
| 27 | RS | Reset (writing 1 resets register to 0x00000000) | W | asicCtrlRegSetRS |

### DMA/Signal Register (0x0FFD0000)
Purpose: DMA operations and signaling. Exact layout unknown, but used for DMA notifications.

| Bit/Field | Description | Related Function |
|-----------|-------------|------------------|
| ? | DMA length, signals, notifications | asicSetDMAWriteNotifyParams, asicCheckDmaLen |

## Register Access Functions

### Read/Write Operations
- `asicCtrlRegRead()`: Reads the main register
- `asicCtrlRegWrite(value)`: Writes to the main register

### Bit Manipulation Functions
- `asicCtrlRegSetIM(value)`: Sets interrupt mask (bit 17)
- `asicCtrlRegSetIF(value)`: Sets interrupt flags (bits 19-21)
- `asicCtrlRegSetRI(value)`: Sets ring indicator (bit 24)
- `asicCtrlRegSetRE(value)`: Sets receive enable (bit 22)
- `asicCtrlRegSetPD(value)`: Sets power down (bit 26)
- `asicCtrlRegSetRS(value)`: Sets reset (bit 27)

## Hardware Behavior

### Reset Operation
Writing 1 to RS bit resets the entire register to 0x00000000, clearing all states.

### Interrupt Generation
Bits 16, 18, 23 trigger interrupts when set, handled by `asicInterruptHandler` and `asicPiHandler`.

### Power Management
PD bit controls power-down mode, likely reducing power consumption during idle periods.

### Relay Control
