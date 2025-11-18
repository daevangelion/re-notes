# N64 Modem Message Queues Analysis

This document catalogs all message queues used in the modem ELF binary, their creation, usage patterns, and API interactions.

## API-Passed Queues

These queues are passed into the public API functions and used for communication between the modem and external applications.

### 1. tom_mgr_evtQ (Event Queue)
- **Passed to**: `tomCreateManager(param_1, param_2, config)` as `param_2`
- **Purpose**: Receives event notifications and status updates from the modem
- **Usage in API**:
  - `tomGetVersion()`: Sends 0x41D if no version buffer provided
  - `tomSetSregs()`: Sends 0x41B (invalid phase) or 0x3FE (error) events
  - `tomDial()`: Sends 0x41B (invalid phase) events
  - `tomAnswer()`: Sends 0x41B (invalid phase) events
  - `tomRead()`: Sends 0x41B (invalid phase) events
  - `tomWrite()`: Sends 0x41B (invalid phase) events
  - `tomHangUp()`: Sends 0x41B (invalid phase) events
  - `tomDestroy()`: Sends 0x41B (invalid phase) events
- **Usage in tomManager**: Sends various event codes (0x3E9, 0x429) for status updates
- **External Usage**: Applications receive async notifications about modem state changes

### 2. tom_mgr_schedQ (Scheduler/Command Queue)
- **Passed to**: `tomCreateManager(param_1, param_2, config)` as `param_1`
- **Purpose**: Receives scheduling commands (currently unused in visible code)
- **Usage**: Stored in `DAT_0004e764` but not actively used in decompiled functions
- **Notes**: May be for future scheduling features or external command input

## Internal Queues

These queues are created internally by the modem for inter-thread communication.

### 3. tom_mgr_cmdQ (Command Queue)
- **Created in**: `tomCreateManager()` via `osCreateMesgQueue(_mgrmsgQ, _mgrmsgQBuf, 1000)`
- **Capacity**: 1000 messages
- **Purpose**: Command queue for the TOM manager thread
- **Usage**:
  - Receives commands from TOM API functions (SET_SREGS=10, DIAL=12, ANSWER=13, READ=14, WRITE=15, HANGUP=16, DESTROY=17)
  - Processed by `tomManager()` main loop
  - High-priority DESTROY commands use `osJamMesg()` instead of `osSendMesg()`
- **Stored as**: `tom_mgr_cmdQ` and `DAT_0004e760`

### 4. _mgrmsgQ (Internal Command Queue)
- **Created in**: `tomCreateManager()` and `tomReset()`
- **Capacity**: 1000 messages
- **Purpose**: Backup/internal command queue
- **Usage**:
  - `tomReset()`: Flushes messages with `osRecvMesg(_mgrmsgQ, 0, 1)`
  - `tomFlush()`: Sends flush command (message=1) via `osSendMesg(_mgrmsgQ, 1, 0)`
- **Notes**: Same as tom_mgr_cmdQ but accessed directly

## ASIC Hardware Queues

Queues used for ASIC hardware interface and interrupt handling.

### 5. asic_respondQ
- **Created in**: `asicStart()` via `osCreateMesgQueue(asic_respondQ, &respond_Buf, 1)`
- **Capacity**: 1 message
- **Purpose**: Synchronizes DMA operations during ASIC initialization
- **Usage**:
  - Blocks `asicStart()` until hardware DMA completes
  - Receives completion messages from OS/hardware DMA operations
- **Data Flow**: OS/hardware → asic_respondQ → asicStart thread

### 6. asic_isrHangQ (ISR Hang Queue)
- **Created in**: `asicStart()` via `osCreateMesgQueue(asic_isrHangQ, &asic_isrHangQBuf, 1)`
- **Capacity**: 1 message
- **Purpose**: Handles "hang up" or ISR requests for disconnection/error recovery
- **Usage**: Receives hang requests in `asicPiHandler`
- **Data Flow**: ISR → asic_isrHangQ → responses to asic_isrHangRetQ

### 7. asic_isrHangRetQ (ISR Hang Return Queue)
- **Created in**: `asicStart()` via `osCreateMesgQueue(asic_isrHangRetQ, &asic_isrHangRetQBuf, 1)`
- **Capacity**: 1 message
- **Purpose**: Acknowledges hang request processing
- **Usage**: Sends null message after hang handling
- **Data Flow**: Response queue paired with asic_isrHangQ

### 8. ASIC Data Queue (&DAT_0006f58c)
- **Created in**: `asicStart()` via `osCreateMesgQueue(&DAT_0006f58c, &DAT_0006f5a4, 5)`
- **Capacity**: 5 messages
- **Purpose**: Core IPC for data exchange notifications
- **Usage**:
  - HW interrupts send messages
  - PI handler receives and processes I/O
- **Data Flow**: Interrupt → PI handler → ASIC data queue → IPC module → API callers

### 9. timer_mq_8 (Timer Queue)
- **Created in**: `asicStart()` (conditional) via `osCreateMesgQueue(timer_mq_8, &timer_mBuf_9, 1)`
- **Capacity**: 1 message
- **Purpose**: Timer synchronization for initialization delays
- **Usage**: Blocks for timer expiration in `asicStart()`
- **Data Flow**: OS-generated timer messages
- **Conditions**: Only if `_first_6 != 0 && _osResetType == 0`

## Queue Usage Patterns

### Message Types Sent to API Queues
- **Event Codes**: See `docs/event_messages.md` for complete event catalog (0x3E9=EVT_IDLE, 0x3EA=EVT_CONNECTED, 0x41B=EVT_INVALID_PHASE, etc.)
- **Command Codes**: 10 (SET_SREGS), 12 (DIAL), 13 (ANSWER), 14 (READ), 15 (WRITE), 16 (HANGUP), 17 (DESTROY)

### Priority Messaging
- `osJamMesg()` used for high-priority DESTROY commands
- `osSendMesg()` used for normal-priority messages
- `osRecvMesg()` with timeout=1 (blocking) or timeout=0 (non-blocking)

### Thread Communication Flow
1. **API Calls** → Send messages to `tom_mgr_cmdQ`
2. **tomManager Thread** → Processes commands, sends events to `tom_mgr_evtQ`
3. **Hardware Interrupts** → Send to ASIC queues → PI handler → IPC
4. **Applications** → Receive events from `tom_mgr_evtQ`

### Global Queue Variables
- `tom_mgr_evtQ`: Event notification queue (API input)
- `tom_mgr_schedQ`: Scheduler queue (API input, unused)
- `tom_mgr_cmdQ`: Command processing queue (internal)
- `DAT_0004e760`: Duplicate reference to tom_mgr_cmdQ
- `DAT_0004e764`: Duplicate reference to tom_mgr_schedQ

## Security/Design Notes
- Queues use fixed-size buffers (1-1000 messages)
- No bounds checking visible in decompiled code
- High-priority messaging could potentially starve normal messages
- Event queue enables async notifications but requires proper handling by applications