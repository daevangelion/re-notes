# N64 Modem ASIC DMA Operations

This document describes the Direct Memory Access (DMA) functionality of the N64 Modem ASIC, based on reverse-engineered DMA-related functions.

## DMA Architecture

### DMA Registers
- **Main DMA Register**: 0x0FFD0000 - Controls DMA operations, signals, and notifications
- **Control Register Integration**: DMA parameters set via `asicSetDMAWriteNotifyParams`

### DMA Types
1. **Write DMA**: Transfers data from ASIC to system memory
2. **Read DMA**: Transfers data from system memory to ASIC
3. **Notification DMA**: Signals completion of operations

## DMA Functions

### asicSetDMAWriteNotifyParams
Configures DMA write notification parameters.

**Parameters:**
- Notification addresses for different DMA channels
- Callback parameters for completion handling

**Behavior:**
- Sets up interrupt-driven notifications for DMA completion
- Configures multiple notification channels

### asicCheckDmaLen
Validates DMA transfer length.

**Parameters:**
- Transfer length to check

**Behavior:**
- Ensures DMA length is within valid ranges
- Prevents buffer overflows/underflows

## DMA Operation Flow

### Write DMA (ASIC → Memory)
1. **Setup**: `asicSetDMAWriteNotifyParams` configures notification addresses
2. **Initiate**: ASIC hardware starts DMA transfer
3. **Transfer**: Data moved from ASIC buffers to system memory
4. **Complete**: Interrupt generated, `asicPiHandler` processes completion
5. **Notify**: Software notified via configured callback addresses

### Read DMA (Memory → ASIC)
1. **Setup**: Configure source buffer and length
2. **Initiate**: DMA transfer started
3. **Transfer**: Data moved to ASIC for processing/modulation
4. **Complete**: Interrupt signals completion

## Hardware DMA Characteristics

### Buffer Management
- **Circular Buffers**: Used for continuous data streaming
- **Size Limits**: Maximum transfer sizes enforced by `asicCheckDmaLen`
- **Alignment**: DMA operations require proper memory alignment

### Performance Considerations
- **Throughput**: DMA enables high-speed data transfer for real-time modem operation
- **Latency**: Interrupt-driven completion minimizes CPU overhead
- **Synchronization**: PI interrupts coordinate with DMA for system bus access

### Error Handling
- **Length Validation**: Prevents invalid transfer sizes
- **Timeout Protection**: DMA operations have timeout mechanisms
- **Recovery**: Failed DMAs trigger error recovery procedures

## Implementation Notes

### Memory Mapping
- DMA addresses must be within valid system memory ranges
- Virtual to physical address translation required for DMA

### Interrupt Coordination
- DMA completions generate PI interrupts
- Interrupt handlers manage DMA state and notify software layers

### Thread Safety
- DMA operations are asynchronous and require proper synchronization
