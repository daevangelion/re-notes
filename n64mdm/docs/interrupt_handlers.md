# N64 Modem Interrupt Handlers and Setup

This document analyzes the interrupt handling system in the modem ASIC interface, including setup and behavior of hardware and PI interrupt handlers.

## Interrupt Setup

Interrupt handlers are installed during `asicStart()` initialization:

### Hardware Interrupt Setup
```c
__osSetHWIntrRoutine(1, asicInterruptHandler, tomStack + 0xfc0);
```
- **Interrupt Number**: 1 (hardware interrupt)
- **Handler Function**: `asicInterruptHandler`
- **Stack**: `tomStack + 0xfc0` (4KB offset into TOM stack)

### Peripheral Interface Interrupt Setup
```c
pcStack_60 = asicPiHandler;
puStack_5c = asic_pi_stack + 0x3fc0;
__osSetPIIntrRoutine(&pcStack_60);
```
- **Handler Function**: `asicPiHandler`
- **Stack**: `asic_pi_stack + 0x3fc0` (16KB offset into ASIC PI stack)

## Hardware Interrupt Handler (`asicInterruptHandler`)

Handles ASIC hardware interrupts from the modem chip. Returns `true` if interrupt was handled, `false` otherwise.

### Handler Logic Flow

1. **Status Check**: Returns `false` if `DAT_0006f57c == 0` (ASIC not initialized)

2. **Register Read**: Reads ASIC status from hardware register `0xffd00c0`
   ```c
   __osEPiRawReadIo(&hw_int_paras, 0xffd00c0, &value_reg_temp_57);
   value_reg_temp_57 = (value_reg_temp_57 >> 16) | (value_reg_temp_57 << 16); // Byte swap
   ```

3. **Interrupt Bit Processing**:
   - **Bit 0 (Data Ready)**: Triggers data reception DMA
   - **Bit 2 (Unknown)**: Sends notification message
   - **Bit 7 (Timer)**: Handles timing calculations

### Data Ready Interrupt (Bit 0)
```c
if (value_reg_temp_57 & 1) {
    // Calculate aligned buffer addresses
    read_buf_aligned = (read_buffer + 0x7F) & 0xFFFFFF80;
    write_buf_aligned = (write_buffer + 0x7F) & 0xFFFFFF80;
    
    // Invalidate cache for DMA read
    osInvalDCache(read_buf_aligned, DAT_0006f580);
    
    // Start DMA read from ASIC
    __osEPiRawStartDma(&hw_int_paras, 0, 0xFFD0000, read_buf_aligned, DAT_0006f580);
    
    // Set status flags
    DAT_0006e3e8 = DAT_0006f580;
    DAT_0006e3ec = 1;
    hw_interrupt_msg_56 = read_buf_aligned;
    DAT_0006e3e4 = write_buf_aligned;
    
    // Notify PI handler
    intHandleSendMesg(&DAT_0006f58c);
}
```

### Unknown Interrupt (Bit 2)
```c
if (value_reg_temp_57 & 4) {
    intHandleSendMesg(DAT_0006f5b8, DAT_0006f5c4);
}
```

### Timer Interrupt (Bit 7)
```c
if (value_reg_temp_57 & 0x80) {
    // Complex timing calculations for timeouts
    current_time = osGetTime();
    // Calculate elapsed time and check thresholds
    if (elapsed_ms >= threshold) {
        // Send timer notification
        intHandleSendMesg(DAT_0006f5b8, DAT_0006f5bc);
    }
}
```

## Peripheral Interface Handler (`asicPiHandler`)

Handles PI (Peripheral Interface) interrupts, coordinating data transfer between ASIC hardware and IPC system.

### Handler Logic Flow

1. **Status Check**: Returns 0 if ASIC not initialized or no messages

2. **Message Reception**: Receives message from ASIC data queue (`&DAT_0006f58c`)

3. **Message Type Dispatch**:
   - **Type 1**: Data transfer operations
   - **Type 2**: Hang/disconnect operations

### Data Transfer Operations (Type 1)
```c
// Read data from IPC
result = IpcRead(DAT_0006f584, DAT_0006f588, buffer, length, &bytes_read, temp_buf);

if (result == 0) {
    // Pad buffer with zeros if needed
    if (bytes_read < length) {
        memset(buffer + bytes_read * 2, 0, (length - bytes_read) * 2);
    }
    
    // Flush cache and start DMA write to ASIC
    osWritebackDCache(buffer, total_bytes);
    __osEPiRawStartDma(&hw_int_paras, 1, 0xFFD0000, buffer, total_bytes);
    
    // Write data back to IPC
    IpcWrite(DAT_0006f584, DAT_0006f588, data, length, temp_buf);
    
    // Send completion notification
    intHandleSendMesg(DAT_0006f5b8, DAT_0006f5c0);
    
    // Reset status flags
    hw_pi_msg_60 = 0;
    DAT_0006e3fc = 0;
    DAT_0006e400 = 0;
    DAT_0006e404 = 2;
}
```

### Hang Operations (Type 2)
```c
// Send hang notification if configured
if (DAT_0006f5d8 != 0) {
    intHandleSendMesg(DAT_0006f5d8, DAT_0006f5dc);
}

// Process hang request from ISR
result = intHandleRecvMesg(asic_isrHangQ, &msg);
if (result == 0) {
    // Read and modify ASIC register to clear hang condition
    __osEPiRawReadIo(&hw_int_paras, 0xffd00c0, &reg_temp_62);
    reg_temp_62 = (reg_temp_62 & 0xFFFF) | ((reg_temp_62 >> 16 & 0xFFBF) << 16);
    __osEPiRawWriteIo(&hw_int_paras, 0xffd00c0);
    
    // Send hang completion
    intHandleSendMesg(asic_isrHangRetQ, 0);
}

// Call hang callback if configured
if (DAT_0006f5d0 != NULL) {
    result = (*DAT_0006f5d0)(DAT_0006f5d4);
}
```

## Interrupt Data Flow

### Normal Data Reception
```
ASIC Hardware Interrupt (Bit 0)
    ↓
asicInterruptHandler
    ↓ (DMA read from ASIC)
intHandleSendMesg(&DAT_0006f58c)
    ↓
asicPiHandler receives message
    ↓ (IPC read, DMA write to ASIC, IPC write)
intHandleSendMesg(DAT_0006f5b8, completion_msg)
    ↓
Application notified via evtQ
```

### Timer Events
```
ASIC Hardware Interrupt (Bit 7)
    ↓
asicInterruptHandler (timing calc)
    ↓
intHandleSendMesg(DAT_0006f5b8, timer_msg)
    ↓
tomManager processes timer event
```

### Hang/Disconnect Events
```
Hang Request → asic_isrHangQ
    ↓
asicPiHandler (Type 2 message)
    ↓ (register manipulation)
intHandleSendMesg(asic_isrHangRetQ)
    ↓
Hang completion acknowledged
```

## Global State Variables

### Hardware Interrupt State
- `DAT_0006f57c`: ASIC initialization status (0=disabled)
- `DAT_0006f580`: DMA transfer size
- `value_reg_temp_57`: ASIC status register value
- `hw_interrupt_msg_56`: Current interrupt message buffer

### PI Handler State
- `DAT_0006f584`: IPC read handle
- `DAT_0006f588`: IPC write handle
- `DAT_0006f5b8`: Notification queue for completions
- `DAT_0006f5d0`: Hang callback function pointer
- `DAT_0006f5d8`: Hang notification queue

## Error Handling

- **Invalid State**: Handlers return early if ASIC not initialized
- **DMA Failures**: No explicit error handling (assumes hardware reliability)
- **IPC Errors**: Operations may fail silently or with error codes
- **Hang Processing**: Robust handling with register manipulation and callbacks

## Performance Considerations

- **Cache Management**: Explicit `osInvalDCache` and `osWritebackDCache` calls
- **DMA Operations**: Raw DMA for high-performance data transfer
- **Interrupt Latency**: Minimal processing in interrupt context
- **Buffer Alignment**: 128-byte alignment for DMA operations

## Security Notes

- **Hardware Access**: Direct register manipulation without bounds checking
- **Callback Execution**: Function pointers executed without validation
- **Buffer Overflows**: Potential issues with IPC data sizes
- **Race Conditions**: Shared state variables accessed from interrupts