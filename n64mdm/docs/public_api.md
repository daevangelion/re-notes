# N64 Modem Public API Functions

This document describes the public API functions exported by the modem ELF binary. These are the functions that external applications call via the ELF loader framework to interact with the modem. All functions use asynchronous message-passing architecture with the TOM manager thread.

**Queue Usage**: See `docs/queue_analysis.md` for detailed queue documentation and `docs/event_messages.md` for complete event message catalog. The API uses two main queues passed during initialization:
- `evtQ` (tom_mgr_evtQ): Receives async event notifications from modem (state changes, errors, status)
- `schedQ` (tom_mgr_schedQ): Reserved for future scheduling commands

## TOM (Top-level Modem) API

The TOM API provides high-level modem management and control functions. Most functions send messages to the manager thread and return immediately.

### tomCreateManager
- **Address**: 00016ac8
- **Signature**: `int tomCreateManager(void* evtQ, void* schedQ, ModemConfig* config)`
- **Arguments**:
  - `evtQ`: OS message queue pointer for receiving event notifications (stored as tom_mgr_evtQ)
  - `schedQ`: OS message queue pointer for scheduler commands (stored as tom_mgr_schedQ, currently unused)
  - `config`: Optional configuration structure (40 bytes, default values used if NULL)
- **Return**: Error code (0 = success, non-zero = failure codes from subsystems)
- **Side Effects**:
  - Creates internal command queue (tom_mgr_cmdQ) with 1000 message capacity
  - Initializes all subsystems: IPC, Pulse dialing, DTMF dialing, CallControl, ASIC hardware, DataPump
  - Creates and starts TOM manager thread (tomManager)
  - Sets global state variables (_created, mgr_flag, etc.)
- **Notes**: One-time initialization function. Fails if already created. Queues must be pre-created by application.

### tomManager
- **Address**: 0001756c
- **Signature**: `void tomManager(void)`
- **Arguments**: None (internal thread function)
- **Return**: None
- **Side Effects**: Main event loop processing dial/answer/read/write requests; handles hardware notifications
- **Notes**: Internal thread function, not called directly by applications.

### tomGetVersion
- **Address**: 00016dd4
- **Signature**: `int tomGetVersion(uint8_t* version)`
- **Arguments**:
  - `version`: Buffer to receive version (4 bytes, or NULL)
- **Return**: 0 on success
- **Side Effects**: If version buffer provided, fills with {0x0B, 0x01, 0x01, 0x01}; sends event notification if no buffer
- **Notes**: Version format appears to be major.minor.patch.build

### tomSetSregs
- **Address**: 00016e38
- **Signature**: `int tomSetSregs(void* msgBuf, void* sregsData)`
- **Arguments**:
  - `msgBuf`: Message buffer for command (16+ bytes)
  - `sregsData`: S-register configuration data
- **Return**: 0 on success, 1 on error
- **Side Effects**: Sends SET_SREGS command to manager thread; updates modem configuration
- **Notes**: Asynchronous - returns before completion.

### tomSetNotification
- **Address**: 00016ee8
- **Signature**: `int tomSetNotification(void* dmaNotify1, void* dmaNotify2, void* dmaNotify3, void* dmaNotify4, int param5)`
- **Arguments**:
  - `dmaNotify1-4`: DMA notification parameters
  - `param5`: Additional parameter
- **Return**: 0
- **Side Effects**: Configures ASIC DMA write notification parameters
- **Notes**: Sets up hardware notification callbacks.

### tomDial
- **Address**: 00016f18
- **Signature**: `int tomDial(void* msgBuf, void* dialData)`
- **Arguments**:
  - `msgBuf`: Message buffer for command
  - `dialData`: Dialing parameters (phone number, etc.)
- **Return**: 0 on success, 1 on error
- **Side Effects**: Sends DIAL command to manager thread; initiates dialing sequence
- **Notes**: Asynchronous operation.

### tomAnswer
- **Address**: 00016fb0
- **Signature**: `int tomAnswer(void* msgBuf)`
- **Arguments**:
  - `msgBuf`: Message buffer for command
- **Return**: 0 on success, 1 on error
- **Side Effects**: Sends ANSWER command to manager thread; answers incoming call
- **Notes**: Asynchronous operation.

### tomRead
- **Address**: 00017030
- **Signature**: `int tomRead(void* msgBuf, void* buffer, size_t length, void* timeout)`
- **Arguments**:
  - `msgBuf`: Message buffer for command
  - `buffer`: Data buffer to fill
  - `length`: Number of bytes to read
  - `timeout`: Timeout parameter
- **Return**: 0 on success, 1 on error
- **Side Effects**: Sends READ command to manager thread; reads data from modem
- **Notes**: Asynchronous I/O operation.

### tomWrite
- **Address**: 000170e4
- **Signature**: `int tomWrite(void* msgBuf, void* data, size_t length, void* timeout)`
- **Arguments**:
  - `msgBuf`: Message buffer for command
  - `data`: Data to transmit
  - `length`: Number of bytes to write
  - `timeout`: Timeout parameter
- **Return**: 0 on success, 1 on error
- **Side Effects**: Sends WRITE command to manager thread; transmits data through modem
- **Notes**: Asynchronous I/O operation.

### tomHangUp
- **Address**: 00017168
- **Signature**: `int tomHangUp(void* msgBuf)`
- **Arguments**:
  - `msgBuf`: Message buffer for command
- **Return**: 0 on success, 1 on error
- **Side Effects**: Sends HANGUP command to manager thread; terminates call
- **Notes**: Asynchronous operation.

### tomDestroy
- **Address**: 000171e8
- **Signature**: `int tomDestroy(void* msgBuf)`
- **Arguments**:
  - `msgBuf`: Message buffer for command
- **Return**: 0 on success, 1 on error
- **Side Effects**: Sends DESTROY command (high priority) to manager thread; shuts down modem
- **Notes**: Uses osJamMesg for priority delivery.

### tomReset
- **Address**: 00017268
- **Signature**: `void tomReset(void)`
- **Arguments**: None
- **Return**: None
- **Side Effects**: Flushes message queue; sends destroy request; resets modem state
- **Notes**: Synchronous reset operation.

### tomGetSregs
- **Address**: 00017328
- **Signature**: `void tomGetSregs(void* sregsBuffer)`
- **Arguments**:
  - `sregsBuffer`: Buffer to receive S-registers (400 bytes)
- **Return**: None
- **Side Effects**: Copies current S-register values to buffer
- **Notes**: Synchronous read operation.

### tomFlush
- **Address**: 00017368
- **Signature**: `void tomFlush(void)`
- **Arguments**: None
- **Return**: None
- **Side Effects**: Sends flush message to manager thread if flushing enabled
- **Notes**: Clears modem buffers.

### tomGetPhase
- **Address**: 0001739c
- **Signature**: `int tomGetPhase(void)`
- **Arguments**: None
- **Return**: Current modem phase/state
- **Side Effects**: None
- **Notes**: Returns tom_phase global variable.

### tomGetRate
- **Address**: 000173a8
- **Signature**: `int tomGetRate(void)`
- **Arguments**: None
- **Return**: Current data transmission rate
- **Side Effects**: None
- **Notes**: Returns DAT_0004e758 (likely rate in bps).

### tomIsAlive
- **Address**: 000173b4
- **Signature**: `int tomIsAlive(void)`
- **Arguments**: None
- **Return**: 1 if modem created/initialized, 0 otherwise
- **Side Effects**: None
- **Notes**: Checks _created global flag.

## Call Control API

The Call Control API provides lower-level call management functions that interface with dialing and data exchange subsystems.

### CallControlStart
- **Address**: 00010e84
- **Signature**: `int CallControlStart(void* ctrlStruct, void* ipcPtr, int sregsPtr)`
- **Arguments**:
  - `ctrlStruct`: Control structure (modified in-place)
  - `ipcPtr`: IPC interface pointer
  - `sregsPtr`: S-registers pointer
- **Return**: 1 on success
- **Side Effects**: Initializes call control state; sets ipc_ptr, dialing_mode, state globals
- **Notes**: Sets up initial state for call control operations.

### CallControlReset
- **Address**: 00010f70
- **Signature**: `int CallControlReset(void* ctrlStruct, void* param2)`
- **Arguments**:
  - `ctrlStruct`: Control structure
  - `param2`: Additional parameter
- **Return**: Status code
- **Side Effects**: Resets call control state to initial values
- **Notes**: Similar to CallControlStart but for reset operation.

### CallControlDial
- **Address**: 0001105c
- **Signature**: `int CallControlDial(void* ctrlStruct, void* dialParams)`
- **Arguments**:
  - `ctrlStruct`: Control structure
  - `dialParams`: Dialing parameters
- **Return**: Status code
- **Side Effects**: Calls do_dial() to initiate dialing sequence
- **Notes**: Handles dialing state machine.

### CallControlDataExchange
- **Address**: 0001114c
- **Signature**: `void CallControlDataExchange(void* ctrlStruct)`
- **Arguments**:
  - `ctrlStruct`: Control structure
- **Return**: None
- **Side Effects**: Calls do_data_exchange() for data transfer during calls
- **Notes**: Main data I/O function during active connections.

### CallControlEventNotify
- **Address**: 00011174
- **Signature**: `int CallControlEventNotify(void* ctrlStruct, void* eventData)`
- **Arguments**:
  - `ctrlStruct`: Control structure
  - `eventData`: Event notification data
- **Return**: Status code
- **Side Effects**: Calls do_event_notify() to handle modem events
- **Notes**: Processes events like ring detection, errors, etc.

### CallControlDestroy
- **Address**: 00011264
- **Signature**: `int CallControlDestroy(void* ctrlStruct)`
- **Arguments**:
  - `ctrlStruct`: Control structure
- **Return**: 1
- **Side Effects**: Sets destroy flag in control structure
- **Notes**: Initiates cleanup of call control resources.