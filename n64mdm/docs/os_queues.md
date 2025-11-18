# OS Message Queues in N64 Modem

## Overview
The N64 modem ELF uses OS message queues for inter-thread communication (IPC) between hardware interfaces, interrupt handlers, and higher-level modem logic. Queues enable synchronization, event notification, and data flow control in a producer-consumer model.

**See Also**: `docs/queue_analysis.md` for comprehensive queue catalog and API interactions.

## Queues Created in `asicStart`

### 1. asic_respondQ
- **Init**: `osCreateMesgQueue(asic_respondQ, &respond_Buf, 1)`
- **Capacity**: 1 message
- **Purpose**: Synchronizes DMA operations during ASIC initialization
- **Usage**: Blocks calling thread until hardware DMA completes
- **Data Flow**: OS/hardware sends completion messages

### 2. asic_isrHangQ
- **Init**: `osCreateMesgQueue(asic_isrHangQ, &asic_isrHangQBuf, 1)`
- **Capacity**: 1 message
- **Purpose**: Handles "hang up" or ISR requests for disconnection/error recovery
- **Usage**: Receives hang requests in `asicPiHandler`
- **Data Flow**: Buffers hang requests; responses sent to `asic_isrHangRetQ`

### 3. asic_isrHangRetQ
- **Init**: `osCreateMesgQueue(asic_isrHangRetQ, &asic_isrHangRetQBuf, 1)`
- **Capacity**: 1 message
- **Purpose**: Acknowledges hang request processing
- **Usage**: Sends null message after hang handling
- **Data Flow**: Response queue paired with `asic_isrHangQ`

### 4. Unnamed Data Queue (&DAT_0006f58c)
- **Init**: `osCreateMesgQueue(&DAT_0006f58c, &DAT_0006f5a4, 5)`
- **Capacity**: 5 messages
- **Purpose**: Core IPC for data exchange notifications
- **Usage**: HW interrupts send messages; PI handler receives and processes I/O
- **Data Flow**: Interrupt → PI handler → IPC module → API callers

### 5. timer_mq_8 (Conditional)
- **Init**: `osCreateMesgQueue(timer_mq_8, &timer_mBuf_9, 1)` (if conditions met)
- **Capacity**: 1 message
- **Purpose**: Timer synchronization for initialization delays
- **Usage**: Blocks for timer expiration in `asicStart`
- **Data Flow**: OS-generated timer messages

## IPC System Architecture
- **Producers**: HW interrupts, OS timers
- **Consumers**: PI handler, main thread
- **Flow**: Interrupt → Handler → IPC → API (no cycles)
- **Thread Safety**: Uses custom wrappers for queue operations

## Integration with Exported Functions
- Queues enable data flow to `CallControlDataExchange`, `IpcRead`/`IpcWrite`
- Notification queues passed as parameters allow asynchronous callbacks
- Prevents race conditions in multi-threaded operations

## Notes
- Based on reverse engineering of MIPS assembly
- Queues use global buffers; monitor for overflow
- No security issues detected