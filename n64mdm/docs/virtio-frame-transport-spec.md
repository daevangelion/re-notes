# VirtIO Frame Transport Device Specification

## Overview

This specification defines the VirtIO Frame Transport Device, a high-performance DMA-based communication interface for transferring complete protocol frames between a guest system (N64) and host system. The device is specifically designed for PPP (Point-to-Point Protocol) frame transport but can be extended to other framed protocols.

## Device Identification

- **Device ID**: 42 (0x2A)
- **Device Name**: VirtIO Frame Transport Device
- **Vendor ID**: 0x1AF4 (QEMU/Red Hat)
- **Version**: 1.0

## Architecture

### Device Window Integration

The device is registered in the VirtIO Device Window Manager at address 0x1F00_0000 and occupies one window slot (8KB). Multiple frame transport devices can coexist using different window slots.

### Memory Map

```
Window Base Address + 0x0000: Device Manager Registers
Window Base Address + 0x0100: Device-Specific Registers
Window Base Address + 0x0200: Virtqueue 0 (TX: Guest → Host)
Window Base Address + 0x0300: Virtqueue 1 (RX: Host → Guest)
Window Base Address + 0x0400: Frame Buffer Area (4KB)
```

## Register Interface

### Device Manager Registers (0x0000-0x00FF)

| Offset | Name | Description |
|--------|------|-------------|
| 0x00 | Magic | Device magic value (0x56494E44 = "VIND") |
| 0x04 | Version | Device version (1) |
| 0x08 | DeviceCount | Number of registered devices |
| 0x0C | SelectedWindow | Currently selected device window |
| 0x10-0x8F | WindowBase[32] | Base addresses for each window |
| 0x90-0x10F | WindowSize[32] | Size of each window |
| 0x110-0x18F | DeviceId[32] | VirtIO device ID for each window |
| 0x190-0x20F | VendorId[32] | Vendor ID for each window |
| 0x210-0x28F | Status[32] | Device status for each window |

### Device-Specific Registers (0x0100-0x01FF)

| Offset | Name | Access | Description |
|--------|------|--------|-------------|
| 0x00 | DeviceFeatures | RO | Device feature bits (64-bit, select with FeaturesSel) |
| 0x04 | DeviceFeatures | RO | Device feature bits (high 32) |
| 0x08 | DriverFeatures | WO | Driver feature bits (64-bit, select with FeaturesSel) |
| 0x0C | DriverFeatures | WO | Driver feature bits (high 32) |
| 0x10 | FeaturesSel | WO | Feature register selector (0=low, 1=high) |
| 0x14 | DeviceFeaturesSel | WO | Device feature selector |
| 0x18 | DriverFeaturesSel | WO | Driver feature selector |
| 0x1C | QueueSel | WO | Virtqueue selector (0=TX, 1=RX) |
| 0x20 | QueueSizeMax | RO | Maximum virtqueue size |
| 0x24 | QueueSize | WO | Actual virtqueue size |
| 0x28 | QueueReady | RW | Virtqueue ready flag |
| 0x30 | QueueDescLow | WO | Descriptor table address (low 32) |
| 0x34 | QueueDescHigh | WO | Descriptor table address (high 32) |
| 0x38 | QueueDriverLow | WO | Driver area address (low 32) |
| 0x3C | QueueDriverHigh | WO | Driver area address (high 32) |
| 0x40 | QueueDeviceLow | WO | Device area address (low 32) |
| 0x44 | QueueDeviceHigh | WO | Device area address (high 32) |
| 0x50 | QueueNotify | WO | Notify device of queue changes |
| 0x60 | InterruptStatus | RO | Interrupt status bits |
| 0x64 | InterruptAck | WO | Acknowledge interrupts |
| 0x70 | Status | RW | Device status |
| 0x80 | ConfigGeneration | RO | Configuration change counter |
| 0x84 | FrameBufferSize | RO | Size of frame buffer area |
| 0x88 | MaxFrameSize | RO | Maximum frame size supported |
| 0x8C | SupportedProtocols | RO | Bitmask of supported protocols |

## Frame Format

### Frame Header Structure

```c
struct FrameHeader {
    uint32_t magic;        // 0x50505050 ('PPPP')
    uint32_t length;       // Frame data length (bytes)
    uint32_t protocol;     // Protocol identifier
    uint32_t checksum;     // CRC32 of frame data
    uint32_t sequence;     // Frame sequence number
    uint32_t timestamp;    // Optional timestamp (microseconds)
    uint32_t flags;        // Frame flags
    uint32_t reserved;     // Reserved for future use
};
```

### Frame Data

Following the header is the protocol-specific payload data. For PPP frames, this contains the complete PPP frame without HDLC framing.

### Frame Footer (Optional)

Some protocols may include additional footer data after the main payload.

## Protocol Support

### PPP Protocol (Primary)

- **Protocol ID**: 0x50505050 ('PPPP')
- **Frame Types**:
  - 0xC021: LCP (Link Control Protocol)
  - 0xC023: PAP (Password Authentication Protocol)
  - 0xC223: CHAP (Challenge Handshake Authentication Protocol)
  - 0x8021: IPCP (IP Control Protocol)
  - 0x0021: IP (Internet Protocol)
  - 0x002D: IPv6 (Internet Protocol version 6)

### Frame Flags

| Bit | Name | Description |
|-----|------|-------------|
| 0 | START_OF_SEQUENCE | First frame in a sequence |
| 1 | END_OF_SEQUENCE | Last frame in a sequence |
| 2 | COMPRESSED | Frame uses compression |
| 3 | ENCRYPTED | Frame is encrypted |
| 4 | HIGH_PRIORITY | High priority frame |
| 5 | ACK_REQUIRED | Acknowledgment required |
| 6 | FRAGMENT | This is a fragment |
| 7 | RESERVED | Reserved for future use |

## Virtqueue Operation

### Transmit Queue (Queue 0: Guest → Host)

1. Driver prepares frame in guest memory
2. Driver creates virtqueue descriptor pointing to frame
3. Driver adds descriptor to available ring
4. Driver notifies device via QueueNotify
5. Device DMA reads frame from guest memory
6. Device validates frame and processes it
7. Device marks descriptor as used
8. Device triggers interrupt (if enabled)

### Receive Queue (Queue 1: Host → Guest)

1. Host prepares frame for guest
2. Device DMA writes frame to guest memory
3. Device creates descriptor pointing to frame
4. Device adds descriptor to used ring
5. Device triggers interrupt
6. Driver processes received frame
7. Driver returns buffer to available ring

## DMA Operation

### Frame Buffer Management

The device provides a 4KB frame buffer area for temporary frame storage:

- **Base Address**: Window + 0x0400
- **Size**: 4096 bytes
- **Organization**: Ring buffer with producer/consumer indices

### DMA Transfer Protocol

1. **Frame Preparation**: Driver writes complete frame to buffer
2. **Descriptor Creation**: Driver creates virtqueue descriptor
3. **DMA Initiation**: Device reads descriptor and initiates DMA
4. **Data Transfer**: Device DMA transfers frame data
5. **Completion**: Device marks transfer complete

## Error Handling

### Frame Validation Errors

| Error Code | Description | Action |
|------------|-------------|--------|
| 0x01 | Invalid magic number | Drop frame, log error |
| 0x02 | Invalid length | Drop frame, log error |
| 0x03 | Checksum mismatch | Drop frame, request retransmit |
| 0x04 | Unsupported protocol | Drop frame, log warning |
| 0x05 | Sequence error | Reorder or request retransmit |
| 0x06 | Buffer overflow | Drop frame, signal error |

### DMA Errors

| Error Code | Description | Recovery |
|------------|-------------|----------|
| 0x10 | DMA timeout | Retry transfer |
| 0x11 | Invalid address | Drop frame, log error |
| 0x12 | Bus error | Reset device |
| 0x13 | Parity error | Retry with ECC |

## Performance Characteristics

### Throughput Targets

- **Maximum Frame Rate**: 1000 frames/second
- **Maximum Data Rate**: 10 Mbps
- **Minimum Latency**: 100 microseconds (DMA transfer time)
- **Maximum Frame Size**: 2048 bytes

### Memory Requirements

- **Guest Memory**: 16KB (virtqueues + frame buffers)
- **Host Memory**: 32KB (PPP stack + frame processing)
- **DMA Buffer**: 4KB (temporary frame storage)

### CPU Overhead

- **Guest CPU**: < 5% (frame preparation and queue management)
- **Host CPU**: < 10% (PPP processing and network I/O)

## Security Considerations

### Frame Validation

1. **Magic Number Check**: Verify frame header magic
2. **Length Bounds**: Ensure frame size is within limits
3. **Checksum Verification**: Validate frame integrity
4. **Protocol Filtering**: Only allow supported protocols

### Access Control

1. **Device Authorization**: Only authorized devices can register
2. **Frame Rate Limiting**: Prevent DoS attacks
3. **Memory Bounds**: Validate all memory accesses
4. **Connection State**: Verify PPP connection state

## Initialization Sequence

### Device Initialization

1. **Reset Device**: Write 0 to Status register
2. **Acknowledge Device**: Set ACKNOWLEDGE bit in Status
3. **Negotiate Features**: Read/write feature bits
4. **Set Driver**: Set DRIVER bit in Status
5. **Configure Virtqueues**: Set up TX and RX queues
6. **Set Driver OK**: Set DRIVER_OK bit in Status

### Connection Establishment

1. **Frame Transport Ready**: Device signals ready via interrupt
2. **PPP Negotiation**: Exchange LCP/PAP/IPCP frames
3. **IP Configuration**: Assign IP addresses via IPCP
4. **Data Transfer**: Begin bidirectional packet flow

## Testing and Validation

### Unit Tests

1. **Frame Validation**: Test magic number, checksum, length checks
2. **DMA Operations**: Verify data transfer integrity
3. **Virtqueue Operation**: Test descriptor processing
4. **Error Handling**: Validate error recovery mechanisms

### Integration Tests

1. **PPP Negotiation**: Complete LCP/PAP/IPCP handshake
2. **Data Transfer**: TCP/UDP packet exchange
3. **Error Recovery**: Test timeout and retransmission
4. **Performance**: Throughput and latency measurements

### Compatibility Tests

1. **Multiple Devices**: Test device window coexistence
2. **Protocol Support**: Verify different PPP implementations
3. **Host Integration**: Test with various network configurations

## Implementation Notes

### Guest Driver Implementation

```c
class FrameTransportDriver {
public:
    void initialize() {
        // Discover device via window manager
        discoverDevice();
        // Initialize virtqueues
        setupVirtqueues();
        // Start frame processing
        startProcessing();
    }
    
    void sendFrame(const void* data, uint32_t length, uint32_t protocol) {
        // Prepare frame header
        FrameHeader* header = allocFrameBuffer();
        header->magic = FRAME_MAGIC;
        header->length = length;
        header->protocol = protocol;
        header->checksum = crc32(data, length);
        
        // Copy data
        memcpy(header + 1, data, length);
        
        // Send via virtqueue
        sendViaVirtqueue(header);
    }
    
    void receiveFrame(void** data, uint32_t* length, uint32_t* protocol) {
        // Receive from virtqueue
        FrameHeader* frame = receiveFromVirtqueue();
        if (validateFrame(frame)) {
            *data = frame + 1;
            *length = frame->length;
            *protocol = frame->protocol;
        }
    }
};
```

### Host Implementation

```cpp
class FrameTransportDevice : public VirtIODevice {
public:
    void processTxFrame() {
        auto descriptor = txQueue.getAvailable();
        if (!descriptor) return;
        
        // DMA read frame
        FrameHeader* frame = dmaRead<FrameHeader>(descriptor.address);
        
        // Validate and process
        if (validateFrame(frame)) {
            processPPPFrame(frame->data, frame->length);
        }
        
        txQueue.markUsed(descriptor.id, descriptor.length);
    }
    
    void sendRxFrame(const void* data, uint32_t length, uint32_t protocol) {
        // Allocate frame buffer
        FrameHeader* frame = allocRxBuffer();
        
        // Prepare frame
        frame->magic = FRAME_MAGIC;
        frame->length = length;
        frame->protocol = protocol;
        frame->checksum = crc32(data, length);
        memcpy(frame->data, data, length);
        
        // Send via RX virtqueue
        sendViaRxQueue(frame);
    }
};
```

## Future Extensions

### Additional Protocols

- **SLIP**: Serial Line Internet Protocol
- **Ethernet**: Direct Ethernet frame transport
- **Custom Protocols**: Application-specific framing

### Advanced Features

- **Frame Compression**: Reduce bandwidth usage
- **Encryption**: Secure frame transport
- **QoS**: Quality of service support
- **Multicast**: Multiple recipient support

### Performance Enhancements

- **Scatter-Gather**: Multi-buffer frame support
- **Zero-Copy**: Direct buffer mapping
- **Hardware Acceleration**: Offload checksums and encryption

## References

- [VirtIO 1.1 Specification](https://docs.oasis-open.org/virtio/virtio/v1.1/virtio-v1.1.html)
- [PPP RFC 1661](https://tools.ietf.org/html/rfc1661)
- [lwIP Documentation](https://www.nongnu.org/lwip/)
- [N64 Hardware Specifications](https://ultra64.ca/files/documentation/)

---

*Specification Version: 1.0*
*Date: November 17, 2025*
*Authors: opencode*</content>
<parameter name="filePath">docs/virtio-frame-transport-spec.md