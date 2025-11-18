# N64 Modem Event Queue Messages and State Machine

This document analyzes the messages sent to the `tom_mgr_evtQ` (event queue) and the modem's state machine based on code flow analysis.

## Modem State Machine

The modem operates with a primary state variable `tom_phase` that controls valid operations and transitions.

### State Definitions

| Phase | Name | Description | Valid Operations |
|-------|------|-------------|------------------|
| -1 | INVALID | Uninitialized or error state | None (rejects all API calls) |
| 0 | DESTROYED | Fully shut down | None |
| 1 | IDLE | Ready for commands | dial, answer, config, destroy |
| 2 | CONNECTED | Link established | hangup, destroy |
| 5 | DATA_MODE | Data transfer active | read, write, hangup, destroy |
| 6 | HANGUP | Disconnecting | destroy |

### State Transitions

```
IDLE (1) ──dial/answer──→ CONNECTED (2)
    │                           │
    │                   read/write active
    │                           ↓
    └───hangup──────────────→ DATA_MODE (5)
                                │
                        hangup──┼──→ HANGUP (6) ──complete──→ IDLE (1)
                                │
                        destroy─┼──→ DESTROYED (0)
```

## Event Messages

Events are sent to `tom_mgr_evtQ` for state changes, errors, and status notifications. All events are sent with `osSendMesg(queue, event_code, 0)`.

### State Change Events

| Code | Name | Trigger | Description |
|------|------|---------|-------------|
| 0x3E9 | EVT_IDLE | Phase → 1 | Modem entered idle/ready state |
| 0x3EA | EVT_CONNECTED | Phase → 2 | Connection established (dial/answer success) |
| 0x3EE | EVT_HANGUP_START | Phase → 6 | Hangup process initiated |
| 0x3F8 | EVT_HANGUP_COMPLETE | Hangup done | Hangup sequence completed |
| 0x403 | EVT_DESTROY_COMPLETE | Destroy done | Full shutdown completed |

### Success Events

| Code | Name | Trigger | Description |
|------|------|---------|-------------|
| 0x3FD | EVT_CONFIG_SET | Config applied | S-registers updated successfully |

### Error Events

#### API Validation Errors
| Code | Name | Trigger | Description |
|------|------|---------|-------------|
| 0x41B | EVT_INVALID_PHASE | API call in wrong phase | Operation not allowed in current state |
| 0x41D | EVT_PARAM_ERROR | Invalid parameters | NULL pointers or bad arguments |
| 0x420 | EVT_CONFIG_PHASE_ERR | Set config not in IDLE | Config changes only allowed when idle |
| 0x423 | EVT_DIAL_PHASE_ERR | Dial not in IDLE | Dial only allowed when idle |
| 0x424 | EVT_ANSWER_PHASE_ERR | Answer not in IDLE | Answer only allowed when idle |
| 0x425 | EVT_READ_PHASE_ERR | Read not in DATA_MODE | Read only allowed during data transfer |
| 0x426 | EVT_WRITE_PHASE_ERR | Write not in DATA_MODE | Write only allowed during data transfer |
| 0x427 | EVT_HANGUP_PHASE_ERR | Hangup in invalid phase | Hangup only allowed in valid phases |

#### Operation Errors
| Code | Name | Trigger | Description |
|------|------|---------|-------------|
| 0x429 | EVT_UNKNOWN_CMD | Unknown command code | Invalid message type received |
| 0x42B | EVT_WRITE_PENDING | Write already queued | Previous write not completed |
| 0x42C | EVT_READ_PENDING | Read already queued | Previous read not completed |
| 0x480 | EVT_CONNECT_FAILED | ASIC connect failed | Hardware connection error |

#### Shutdown Errors
| Code | Name | Trigger | Description |
|------|------|---------|-------------|
| 0x443 | EVT_PULSE_DESTROY_ERR | Pulse cleanup failed | Pulse dialing subsystem error |
| 0x44D | EVT_DTMF_DESTROY_ERR | DTMF cleanup failed | DTMF dialing subsystem error |
| 0x459 | EVT_IPC_CLOSE_ERR | IPC close failed | Inter-process communication error |
| 0x45A | EVT_IPC_DESTROY_ERR | IPC destroy failed | IPC subsystem error |
| 0x468 | EVT_DP_DESTROY_ERR | DataPump destroy failed | Data pump subsystem error |
| 0x46F | EVT_CC_DESTROY_ERR | CallControl destroy failed | Call control subsystem error |
| 0x486 | EVT_ASIC_DESTROY_ERR | ASIC destroy failed | Hardware interface error |

### Special Events
| Code | Name | Trigger | Description |
|------|------|---------|-------------|
| 0x3FE | EVT_CONFIG_ERROR | Config operation failed | General configuration error |

## Event Flow Analysis

### Initialization Flow
```
tomCreateManager() → tomManager thread starts → Sends 0x3E9 (EVT_IDLE) when ready
```

### Dial Flow
```
API: tomDial() → Queue command → tomManager processes → do_dial_request()
    Success: ASIC connect → Phase=2 → Send 0x3EA (EVT_CONNECTED)
    Failure: Send 0x480 (EVT_CONNECT_FAILED) or 0x423 (EVT_DIAL_PHASE_ERR)
```

### Answer Flow
```
API: tomAnswer() → Queue command → tomManager processes → do_answer_request()
    Success: ASIC connect → Phase=2 → Send 0x3EA (EVT_CONNECTED)
    Failure: Send 0x480 (EVT_CONNECT_FAILED) or 0x424 (EVT_ANSWER_PHASE_ERR)
```

### Data Transfer Flow
```
API: tomRead()/tomWrite() → Queue command → tomManager processes → do_read/write_request()
    Success: Queue for processing (pending_read/write_request)
    Failure: Send 0x425/0x426 (PHASE_ERR) or 0x42C/0x42B (PENDING)
```

### Hangup Flow
```
API: tomHangUp() → Queue command → tomManager processes → do_hang_up_request()
    Start: Phase=6 → Send 0x3EE (EVT_HANGUP_START)
    Complete: Reset state → Phase=1 → Send 0x3F8 (EVT_HANGUP_COMPLETE) + 0x3E9 (EVT_IDLE)
    Error: Send 0x427 (EVT_HANGUP_PHASE_ERR)
```

### Destroy Flow
```
API: tomDestroy() → High-priority queue → tomManager processes → do_destroy_request()
    Success: Cleanup all subsystems → Phase=-1 → Send 0x403 (EVT_DESTROY_COMPLETE)
    Partial failure: Send subsystem error codes → Still attempt full cleanup
```

### Configuration Flow
```
API: tomSetSregs() → Queue command → tomManager processes → do_set_config_request()
    Success: Apply config → Send 0x3FD (EVT_CONFIG_SET)
    Failure: Send 0x420 (PHASE_ERR) or 0x3FE (general error)
```

## Event Handling Requirements

Applications using the modem must:

1. **Monitor evtQ continuously** - Events are the primary way to know operation status
2. **Handle async responses** - API calls return immediately, results come via events
3. **Check event codes** - Distinguish between state changes, successes, and errors
4. **Maintain state awareness** - Use events to track tom_phase equivalent
5. **Handle error recovery** - Events indicate what went wrong and potential recovery actions

## State Machine Validation

The code enforces strict state transitions:

- **IDLE only**: Config, dial, answer operations
- **CONNECTED only**: Hangup operations  
- **DATA_MODE only**: Read/write operations
- **Any valid state**: Destroy operations
- **INVALID state**: Rejects all operations with EVT_INVALID_PHASE

This ensures the modem maintains consistent internal state and prevents invalid operations.