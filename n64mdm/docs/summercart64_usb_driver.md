# SummerCart64 USB Driver for Generic Framework

This document describes the implementation of a SummerCart64 USB driver that integrates with the generic communication device driver framework, enabling PPPD-based internet connectivity for N64 applications.

## Driver Architecture

The SummerCart64 USB driver bridges PPPD's serial expectations with the USB packet protocol using a simple TLV (Type-Length-Value) framing approach.

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│    PPPD     │    │ Virtual TTY  │    │  TLV Frame  │    │ SummerCart64│
│             │    │   Bridge     │    │  Wrapper    │    │    USB      │
│ • HDLC PPP  │───►│ • PTY pair   │───►│ • Type/     │───►│ • USB 'U'   │
│ • Serial I/F│    │ • HDLC read  │    │   Length/   │    │   command   │
│ • IP routing│    │ • Frame wrap │    │   Value     │    │ • PKT 'U'   │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

## TLV Framing Protocol

PPP frames are encapsulated using a simple TLV format within USB packet payloads:

### Frame Structure
```
USB Packet Payload (up to 64KB):
┌─────────────┬─────────────┬─────────────┬─────────────────┬─────────────┐
│ Frame Type  │ Frame Length│ PPP HDLC    │   Checksum      │
│ (1 byte)    │ (2 bytes)   │ Frame       │   (2 bytes)     │
│             │             │ (variable)  │                 │
└─────────────┴─────────────┴─────────────┴─────────────────┘
```

### Frame Types
| Type | Name | Description |
|------|------|-------------|
| 0x01 | PPP_DATA | Regular PPP data frames (IP, etc.) |
| 0x02 | PPP_CONTROL | PPP control frames (LCP, IPCP, etc.) |
| 0x03 | STATUS_CONNECTED | Connection established |
| 0x04 | STATUS_DISCONNECTED | Connection lost |
| 0x05 | ERROR_FRAME | Frame error notification |

### Checksum
- CRC-16-CCITT polynomial: 0x1021
- Calculated over Frame Type + Frame Length + PPP HDLC Frame
- Big-endian byte order

## DeviceDriver Implementation

```c
typedef struct SummerCart64Driver {
    DeviceDriver base;  // Must be first
    
    // USB connection
    int usb_fd;
    char usb_device_path[256];
    
    // PTY for PPPD
    int pty_master;
    int pty_slave;
    char pty_path[256];
    
    // Frame buffers
    uint8_t* tx_buffer;
    uint8_t* rx_buffer;
    size_t buffer_size;
    
    // PPPD process
    pid_t pppd_pid;
    int pppd_status;
    
    // USB protocol state
    uint32_t usb_sequence;
    uint8_t usb_state;
} SummerCart64Driver;

DeviceDriver* create_summercart64_driver(void) {
    SummerCart64Driver* driver = calloc(1, sizeof(SummerCart64Driver));
    
    // Initialize function pointers
    driver->base.init = sc64_init;
    driver->base.destroy = sc64_destroy;
    driver->base.connect = sc64_connect;
    driver->base.disconnect = sc64_disconnect;
    driver->base.send_data = sc64_send_data;
    driver->base.receive_data = sc64_receive_data;
    driver->base.set_config = sc64_set_config;
    driver->base.get_config = sc64_get_config;
    driver->base.get_status = sc64_get_status;
    driver->base.reset = sc64_reset;
    driver->base.handle_interrupt = NULL;  // USB is polled
    driver->base.set_notification_callback = sc64_set_callback;
    
    return (DeviceDriver*)driver;
}
```

## Core Functions

### Initialization (`sc64_init`)

```c
int sc64_init(DeviceDriver* driver, DeviceConfig* config) {
    SummerCart64Driver* sc64 = (SummerCart64Driver*)driver;
    
    // Open USB device
    sc64->usb_fd = open("/dev/ttyACM0", O_RDWR | O_NOCTTY);
    if (sc64->usb_fd < 0) return -1;
    
    // Configure USB serial (115200 8N1, no flow control)
    struct termios tty;
    tcgetattr(sc64->usb_fd, &tty);
    cfsetospeed(&tty, B115200);
    cfsetispeed(&tty, B115200);
    tty.c_cflag &= ~PARENB;  // No parity
    tty.c_cflag &= ~CSTOPB;  // 1 stop bit
    tty.c_cflag &= ~CSIZE;
    tty.c_cflag |= CS8;      // 8 bits
    tty.c_cflag &= ~CRTSCTS; // No flow control
    tcsetattr(sc64->usb_fd, TCSANOW, &tty);
    
    // Create PTY pair for PPPD
    sc64->pty_master = posix_openpt(O_RDWR | O_NOCTTY);
    if (sc64->pty_master < 0) return -1;
    
    grantpt(sc64->pty_master);
    unlockpt(sc64->pty_master);
    
    // Get slave path for PPPD
    strcpy(sc64->pty_path, ptsname(sc64->pty_master));
    
    // Allocate buffers
    sc64->buffer_size = 65536;  // 64KB
    sc64->tx_buffer = malloc(sc64->buffer_size);
    sc64->rx_buffer = malloc(sc64->buffer_size);
    
    return 0;
}
```

### Connection Management (`sc64_connect`)

```c
int sc64_connect(DeviceDriver* driver, ConnectParams* params) {
    SummerCart64Driver* sc64 = (SummerCart64Driver*)driver;
    
    // Start PPPD process
    char pppd_cmd[512];
    snprintf(pppd_cmd, sizeof(pppd_cmd),
             "pppd %s 115200 noauth nocrtscts local passive persist maxfail 0",
             sc64->pty_path);
    
    sc64->pppd_pid = fork();
    if (sc64->pppd_pid == 0) {
        // Child process - exec PPPD
        execl("/bin/sh", "sh", "-c", pppd_cmd, NULL);
        exit(1);
    }
    
    // Start bridge threads
    pthread_t tx_thread, rx_thread;
    pthread_create(&tx_thread, NULL, sc64_tx_bridge, sc64);
    pthread_create(&rx_thread, NULL, sc64_rx_bridge, sc64);
    
    // Wait for PPP connection
    // Monitor PPPD status and send STATUS_CONNECTED frame
    
    return 0;
}
```

## Bridge Threads

### TX Bridge (Host → N64)

```c
void* sc64_tx_bridge(void* arg) {
    SummerCart64Driver* sc64 = (SummerCart64Driver*)arg;
    
    while (sc64->usb_state == USB_CONNECTED) {
        // Read HDLC frame from PTY
        ssize_t bytes_read = read(sc64->pty_master, sc64->tx_buffer + 4, 
                                  sc64->buffer_size - 8);
        
        if (bytes_read > 0) {
            // Wrap in TLV frame
            uint8_t frame_type = (bytes_read < 100) ? 0x02 : 0x01; // Control vs Data
            uint16_t frame_length = bytes_read;
            
            // Add TLV header
            sc64->tx_buffer[0] = frame_type;
            sc64->tx_buffer[1] = (frame_length >> 8) & 0xFF;
            sc64->tx_buffer[2] = frame_length & 0xFF;
            
            // Add checksum
            uint16_t checksum = crc16_ccitt(sc64->tx_buffer, bytes_read + 3);
            sc64->tx_buffer[bytes_read + 3] = (checksum >> 8) & 0xFF;
            sc64->tx_buffer[bytes_read + 4] = checksum & 0xFF;
            
            // Send via USB
            sc64_usb_send_packet(sc64, 'U', 0, sc64->tx_buffer, bytes_read + 5);
        }
    }
    
    return NULL;
}
```

### RX Bridge (N64 → Host)

```c
void* sc64_rx_bridge(void* arg) {
    SummerCart64Driver* sc64 = (SummerCart64Driver*)arg;
    
    while (sc64->usb_state == USB_CONNECTED) {
        // Receive USB packet
        uint8_t pkt_type;
        uint32_t pkt_length;
        ssize_t bytes_read = sc64_usb_receive_packet(sc64, &pkt_type, 
                                                     sc64->rx_buffer, 
                                                     sc64->buffer_size);
        
        if (bytes_read > 0 && pkt_type == 'U') {
            // Parse TLV frame
            uint8_t frame_type = sc64->rx_buffer[0];
            uint16_t frame_length = (sc64->rx_buffer[1] << 8) | sc64->rx_buffer[2];
            
            // Verify checksum
            uint16_t received_checksum = (sc64->rx_buffer[frame_length + 3] << 8) | 
                                        sc64->rx_buffer[frame_length + 4];
            uint16_t calculated_checksum = crc16_ccitt(sc64->rx_buffer, frame_length + 3);
            
            if (received_checksum == calculated_checksum) {
                // Forward HDLC frame to PPPD
                write(sc64->pty_master, sc64->rx_buffer + 3, frame_length);
            }
        }
    }
    
    return NULL;
}
```

## USB Protocol Implementation

### Packet Sending

```c
int sc64_usb_send_packet(SummerCart64Driver* sc64, char cmd, uint32_t arg0, 
                        uint8_t* data, size_t data_len) {
    // Build CMD packet
    uint8_t packet[12 + data_len];
    
    // Header
    memcpy(packet, "CMD", 3);
    packet[3] = cmd;
    
    // Arguments (big-endian)
    packet[4] = (arg0 >> 24) & 0xFF;
    packet[5] = (arg0 >> 16) & 0xFF;
    packet[6] = (arg0 >> 8) & 0xFF;
    packet[7] = arg0 & 0xFF;
    
    // Data length (big-endian)
    uint32_t data_length_be = htonl(data_len);
    memcpy(packet + 8, &data_length_be, 4);
    
    // Data
    if (data && data_len > 0) {
        memcpy(packet + 12, data, data_len);
    }
    
    // Send packet
    return write(sc64->usb_fd, packet, 12 + data_len);
}
```

### Packet Receiving

```c
ssize_t sc64_usb_receive_packet(SummerCart64Driver* sc64, uint8_t* pkt_type,
                               uint8_t* buffer, size_t max_len) {
    uint8_t header[8];
    
    // Read packet header
    ssize_t header_read = read(sc64->usb_fd, header, 8);
    if (header_read != 8) return -1;
    
    // Check for PKT identifier
    if (memcmp(header, "PKT", 3) != 0) return -1;
    
    *pkt_type = header[3];
    
    // Read data length
    uint32_t data_length;
    memcpy(&data_length, header + 4, 4);
    data_length = ntohl(data_length);
    
    // Read data
    if (data_length > max_len) return -1;
    return read(sc64->usb_fd, buffer, data_length);
}
```

## PPPD Integration

### PPPD Configuration
```bash
# /etc/ppp/options.sc64
noauth
nocrtscts
local
passive
persist
maxfail 0
115200

# Usage
pppd /dev/pts/X file /etc/ppp/options.sc64
```

### IP Configuration
- PPPD handles IP address assignment
- N64 gets IP via PPP negotiation
- Host acts as PPP server (provides IP to N64)

## Error Handling

### USB Errors
- **Timeout**: Retry with exponential backoff
- **Checksum failure**: Request retransmission via control frame
- **Buffer overflow**: Fragment large frames

### PPPD Errors
- **Process crash**: Restart PPPD automatically
- **Connection loss**: Send STATUS_DISCONNECTED frame
- **Authentication failure**: Log and notify application

## Performance Considerations

### Buffer Sizing
- **USB MTU**: 64KB (SummerCart64 limit)
- **PPP MTU**: 1500 bytes (standard)
- **HDLC overhead**: ~6 bytes per frame
- **TLV overhead**: 5 bytes per frame

### Latency Optimization
- **Batch small frames**: Combine multiple small PPP frames
- **Priority queuing**: Control frames before data frames
- **USB bulk transfers**: Maximize throughput

## Testing and Debugging

### Debug Interface
```c
// Enable debug output
sc64_usb_send_packet(sc64, 'X', 0xDEADBEEF, NULL, 0);  // Debug marker

// Read debug buffer
sc64_usb_send_packet(sc64, 'm', 0x1FFF0000, NULL, 0);  // IS-Viewer address
```

### PPPD Logging
```bash
# Enable PPPD debug logging
pppd debug logfile /var/log/pppd.log
```

## Integration with Framework

```c
// Create and register driver
DeviceDriver* sc64_driver = create_summercart64_driver();
FrameworkConfig config = {
    .evtQ = evt_queue,
    .schedQ = sched_queue,
    .device_driver = sc64_driver,
    .modem_config = NULL  // USB driver doesn't need modem config
};

int result = tomCreateManagerEx(&config);
if (result == 0) {
    // Framework ready - PPPD will be started when tomDial() is called
    tomDial(msg_buf, dial_params);  // Starts PPP connection
}
```

This driver provides a clean bridge between PPPD's serial expectations and SummerCart64's USB packet protocol, enabling internet connectivity for N64 applications through standard PPP negotiation.