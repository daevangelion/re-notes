# Generic Communication Device Driver Framework Design

Based on the reverse-engineered N64 modem firmware, this document proposes a design for a generic driver framework that maintains the same public API but allows integration with different communication devices (modems, network cards, serial devices, etc.).

## Framework Architecture Overview

The framework maintains the proven async message-passing architecture while abstracting hardware-specific details through a device driver interface.

```
┌─────────────────────────────────────────────────────────────┐
│                    Public API Layer                         │
│  tomCreateManager, tomDial, tomRead, tomWrite, etc.         │
└─────────────────────┬───────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────────┐
│              Framework Core (TOM Manager)                  │
│  - Message queue processing                                 │
│  - State machine management                                 │
│  - Event notification system                                │
└─────────────────────┬───────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────────┐
│            Device Driver Abstraction Layer                 │
│  - Hardware-independent operations                          │
│  - Standardized driver interface                           │
└─────────────────────┬───────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────────┐
│              Device-Specific Drivers                       │
│  - Modem ASIC driver                                       │
│  - Network card driver                                     │
│  - Serial device driver                                    │
│  - Custom device drivers                                   │
└─────────────────────────────────────────────────────────────┘
```

## Core Framework Components

### 1. Public API (Unchanged)
The public API remains identical to maintain compatibility:

```c
// Manager lifecycle
int tomCreateManager(void* evtQ, void* schedQ, ModemConfig* config);
int tomDestroy(void* msgBuf);

// Communication operations
int tomDial(void* msgBuf, void* dialData);
int tomAnswer(void* msgBuf);
int tomRead(void* msgBuf, void* buffer, size_t length, void* timeout);
int tomWrite(void* msgBuf, void* data, size_t length, void* timeout);
int tomHangUp(void* msgBuf);

// Configuration
int tomSetSregs(void* msgBuf, void* sregsData);
int tomGetSregs(void* sregsBuffer);
int tomSetNotification(void* dmaNotify1, void* dmaNotify2, void* dmaNotify3, void* dmaNotify4, int param5);

// Status queries
int tomGetVersion(uint8_t* version);
int tomGetPhase(void);
int tomGetRate(void);
int tomIsAlive(void);
```

### 2. Framework Core (TOM Manager)
The core maintains the same message processing and state management:

- **Message Queues**: `tom_mgr_cmdQ` for commands, `tom_mgr_evtQ` for events
- **State Machine**: `tom_phase` with states: INVALID(-1), DESTROYED(0), IDLE(1), CONNECTED(2), DATA_MODE(5), HANGUP(6)
- **Event System**: Same event codes (0x3E9=EVT_IDLE, 0x3EA=EVT_CONNECTED, etc.)
- **Thread Management**: Manager thread processes commands asynchronously

### 3. Device Driver Abstraction Layer

New abstraction layer that defines the interface all device drivers must implement:

```c
typedef struct DeviceDriver {
    // Initialization and cleanup
    int (*init)(DeviceDriver* driver, DeviceConfig* config);
    int (*destroy)(DeviceDriver* driver);
    
    // Connection management
    int (*connect)(DeviceDriver* driver, ConnectParams* params);
    int (*disconnect)(DeviceDriver* driver);
    
    // Data transfer
    int (*send_data)(DeviceDriver* driver, void* data, size_t length);
    int (*receive_data)(DeviceDriver* driver, void* buffer, size_t max_length, size_t* received);
    
    // Configuration
    int (*set_config)(DeviceDriver* driver, DeviceConfig* config);
    int (*get_config)(DeviceDriver* driver, DeviceConfig* config);
    
    // Status and control
    int (*get_status)(DeviceDriver* driver, DeviceStatus* status);
    int (*reset)(DeviceDriver* driver);
    
    // Interrupt/event handling
    int (*handle_interrupt)(DeviceDriver* driver, InterruptType type, void* data);
    int (*set_notification_callback)(DeviceDriver* driver, NotificationCallback callback);
    
    // Device-specific data
    void* private_data;
} DeviceDriver;
```

## Device Driver Implementations

### Modem ASIC Driver (Original)
Implements the existing ASIC interface:

```c
DeviceDriver* create_modem_asic_driver(void) {
    DeviceDriver* driver = malloc(sizeof(DeviceDriver));
    
    driver->init = asicStart;
    driver->destroy = asicDestroy;
    driver->connect = asicConnect;
    driver->disconnect = asicDisconnect;
    driver->send_data = asicDataExchange; // Adapted for send
    driver->receive_data = asicDataExchange; // Adapted for receive
    driver->set_config = asicCtrlRegWrite; // Register writes
    driver->get_config = asicCtrlRegRead; // Register reads
    driver->get_status = asicCheckDmaLen; // Status checks
    driver->reset = asicCtrlRegSetRS; // Reset signal
    driver->handle_interrupt = asicInterruptHandler;
    driver->set_notification_callback = asicSetDMAWriteNotifyParams;
    
    return driver;
}
```

### Network Card Driver (Example)
Hypothetical Ethernet/network card implementation:

```c
DeviceDriver* create_network_driver(void) {
    DeviceDriver* driver = malloc(sizeof(DeviceDriver));
    
    driver->init = network_init;
    driver->destroy = network_cleanup;
    driver->connect = network_connect; // DHCP, establish link
    driver->disconnect = network_disconnect;
    driver->send_data = network_send_packet;
    driver->receive_data = network_receive_packet;
    driver->set_config = network_set_ip_config;
    driver->get_config = network_get_ip_config;
    driver->get_status = network_get_link_status;
    driver->reset = network_reset_interface;
    driver->handle_interrupt = network_interrupt_handler;
    driver->set_notification_callback = network_set_callback;
    
    return driver;
}
```

### SummerCart64 USB Driver (PPP Network)
For USB-based PPP connectivity via SummerCart64 flashcart:

```c
DeviceDriver* create_summercart64_driver(void) {
    SummerCart64Driver* driver = calloc(1, sizeof(SummerCart64Driver));

    driver->base.init = sc64_init;
    driver->base.destroy = sc64_destroy;
    driver->base.connect = sc64_connect;        // Starts PPPD + bridge threads
    driver->base.disconnect = sc64_disconnect;  // Stops PPPD + cleanup
    driver->base.send_data = sc64_send_data;    // TLV-framed PPP data
    driver->base.receive_data = sc64_receive_data; // From USB packets
    driver->base.set_config = sc64_set_config;  // USB/SummerCart64 config
    driver->base.get_config = sc64_get_config;
    driver->base.get_status = sc64_get_status;  // PPPD + USB status
    driver->base.reset = sc64_reset;           // Reset USB + PPPD
    driver->base.handle_interrupt = NULL;      // USB is polled, not interrupt-driven
    driver->base.set_notification_callback = sc64_set_callback;

    return (DeviceDriver*)driver;
}
```

**See `docs/summercart64_usb_driver.md` for complete implementation details.**

## Framework Integration

### Driver Registration
```c
typedef struct FrameworkConfig {
    void* evtQ;
    void* schedQ;
    DeviceDriver* device_driver;
    ModemConfig* modem_config; // For compatibility
} FrameworkConfig;

int tomCreateManagerEx(FrameworkConfig* config) {
    // Store driver reference
    g_device_driver = config->device_driver;
    
    // Initialize driver
    if (g_device_driver->init(g_device_driver, config->modem_config) != 0) {
        return -1;
    }
    
    // Setup queues and thread (same as original)
    // ...
    
    return 0;
}
```

### Command Processing Adaptation
The TOM manager command processing is updated to call device driver methods:

```c
void do_dial_request(int param_1) {
    if (tom_phase == 1) {
        // Extract dial parameters from message
        ConnectParams params = extract_dial_params(param_1);
        
        // Call device driver
        int result = g_device_driver->connect(g_device_driver, &params);
        
        if (result == 0) {
            tom_phase = 2; // CONNECTED
            send_event(EVT_CONNECTED);
        } else {
            send_event(EVT_CONNECT_FAILED);
        }
    } else {
        send_event(EVT_DIAL_PHASE_ERR);
    }
}
```

## Configuration and Compatibility

### Device-Specific Configuration
```c
typedef struct DeviceConfig {
    DeviceType type;
    union {
        ModemConfig modem;
        NetworkConfig network;
        SerialConfig serial;
        void* custom;
    } config;
} DeviceConfig;
```

### Backward Compatibility
- Original modem API calls work unchanged
- Existing applications continue to function
- New device types require driver implementation

## Benefits of This Design

1. **API Stability**: Public interface remains unchanged
2. **Hardware Flexibility**: Support for different device types (modems, USB devices, networks)
3. **Modular Architecture**: Clean separation of concerns
4. **Extensibility**: Easy to add new device drivers (see SummerCart64 USB driver example)
5. **Performance**: Maintains async architecture
6. **Compatibility**: Existing code continues to work
7. **Protocol Agnostic**: Framework handles different transport protocols (serial, USB, network)

## Implementation Considerations

### Thread Safety
- Device drivers must be thread-safe
- Framework core handles synchronization
- Interrupt handlers need careful design

### Error Handling
- Device-specific errors mapped to standard event codes
- Graceful degradation for unsupported operations
- Timeout handling for device operations

### Memory Management
- Device drivers responsible for their own memory
- Framework provides buffer management
- DMA buffer alignment requirements

### Interrupt Handling
- Device drivers provide interrupt handlers
- Framework routes interrupts appropriately
- Stack allocation for interrupt contexts

This design allows the proven modem framework architecture to be reused for other communication devices while maintaining API compatibility.