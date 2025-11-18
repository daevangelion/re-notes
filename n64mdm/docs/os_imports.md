# N64 Modem OS Imports

This document lists the external N64 OS functions imported by the modem ELF binary. These are system calls provided by the Nintendo 64 operating system that the modem firmware depends on for threading, memory management, I/O operations, and other low-level services.

## Threading Functions

### osCreateThread
- **Import**: osCreateThread from <EXTERNAL>
- **Description**: Creates a new thread of execution
- **Usage**: Used to create the main modem manager thread and other worker threads

### osStartThread
- **Import**: osStartThread from <EXTERNAL>
- **Description**: Starts execution of a created thread
- **Usage**: Activates modem threads after creation

### osDestroyThread
- **Import**: osDestroyThread from <EXTERNAL>
- **Description**: Destroys a thread and cleans up resources
- **Usage**: Cleanup when shutting down modem threads

### osYieldThread
- **Import**: osYieldThread from <EXTERNAL>
- **Description**: Yields CPU time to other threads
- **Usage**: Cooperative multitasking in modem operations

## Message Queue Functions

### osCreateMesgQueue
- **Import**: osCreateMesgQueue from <EXTERNAL>
- **Description**: Creates a message queue for inter-thread communication
- **Usage**: Sets up IPC between modem components

### osSendMesg
- **Import**: osSendMesg from <EXTERNAL>
- **Description**: Sends a message to a message queue
- **Usage**: Modem components communicate via message passing

### osRecvMesg
- **Import**: osRecvMesg from <EXTERNAL>
- **Description**: Receives a message from a message queue
- **Usage**: Blocks waiting for modem events and data

### osJamMesg
- **Import**: osJamMesg from <EXTERNAL>
- **Description**: Sends a message to the front of a queue (high priority)
- **Usage**: Urgent modem notifications

## Memory Management Functions

### osMalloc
- **Import**: osMalloc from <EXTERNAL>
- **Description**: Allocates memory from the heap
- **Usage**: Dynamic memory allocation for modem buffers

### osFree
- **Import**: osFree from <EXTERNAL>
- **Description**: Frees previously allocated memory
- **Usage**: Memory cleanup and buffer management

### bzero
- **Import**: bzero from <EXTERNAL>
- **Description**: Zeroes out a block of memory
- **Usage**: Initializes data structures and buffers

### bcopy
- **Import**: bcopy from <EXTERNAL>
- **Description**: Copies memory from one location to another
- **Usage**: Data copying operations in modem processing

### osWritebackDCache
- **Import**: osWritebackDCache from <EXTERNAL>
- **Description**: Flushes data cache to main memory
- **Usage**: Ensures DMA operations see correct data

### osWritebackDCacheAll
- **Import**: osWritebackDCacheAll from <EXTERNAL>
- **Description**: Flushes entire data cache
- **Usage**: Cache management for hardware operations

### osInvalDCache
- **Import**: osInvalDCache from <EXTERNAL>
- **Description**: Invalidates data cache lines
- **Usage**: Cache coherency for DMA buffers

## I/O and Peripheral Functions

### osEPiStartDma
- **Import**: osEPiStartDma from <EXTERNAL>
- **Description**: Starts DMA transfer to/from peripheral interface
- **Usage**: Hardware data transfer for ASIC communication

### osEPiReadIo
- **Import**: osEPiReadIo from <EXTERNAL>
- **Description**: Reads from peripheral I/O register
- **Usage**: ASIC register access

### osEPiWriteIo
- **Import**: osEPiWriteIo from <EXTERNAL>
- **Description**: Writes to peripheral I/O register
- **Usage**: ASIC control register writes

### osVirtualToPhysical
- **Import**: osVirtualToPhysical from <EXTERNAL>
- **Description**: Converts virtual address to physical address
- **Usage**: DMA operations requiring physical addresses

## Timing Functions

### osSetTimer
- **Import**: osSetTimer from <EXTERNAL>
- **Description**: Sets a timer for delayed execution
- **Usage**: Modem timing operations and timeouts

### osStopTimer
- **Import**: osStopTimer from <EXTERNAL>
- **Description**: Stops a running timer
- **Usage**: Cancel timer operations

### osGetTime
- **Import**: osGetTime from <EXTERNAL>
- **Description**: Gets current system time
- **Usage**: Time-based modem operations

### osGetCount
- **Import**: osGetCount from <EXTERNAL>
- **Description**: Gets CPU cycle counter value
- **Usage**: High-precision timing measurements

## Interrupt Handling Functions

### __osSetHWIntrRoutine
- **Import**: __osSetHWIntrRoutine from <EXTERNAL>
- **Description**: Sets hardware interrupt handler
- **Usage**: Installs `asicInterruptHandler` for ASIC hardware interrupts (interrupt 1)

### __osSetPIIntrRoutine
- **Import**: __osSetPIIntrRoutine from <EXTERNAL>
- **Description**: Sets peripheral interface interrupt handler
- **Usage**: Installs `asicPiHandler` for PI interrupt coordination

### __osDisableInt
- **Import**: __osDisableInt from <EXTERNAL>
- **Description**: Disables interrupts
- **Usage**: Critical sections in modem code

### __osRestoreInt
- **Import**: __osRestoreInt from <EXTERNAL>
- **Description**: Restores interrupt state
- **Usage**: Exits critical sections

## Mathematical Functions

### sins
- **Import**: sins from <EXTERNAL>
- **Description**: Sine function (fixed-point)
- **Usage**: Signal processing in modem algorithms

### __sinf
- **Import**: __sinf from <EXTERNAL>
- **Description**: Sine function (floating-point)
- **Usage**: Mathematical computations

### __cosf
- **Import**: __cosf from <EXTERNAL>
- **Description**: Cosine function (floating-point)
- **Usage**: Signal processing

### sqrt_int
- **Import**: sqrt_int from <EXTERNAL>
- **Description**: Integer square root
- **Usage**: Mathematical calculations

## Other System Functions

### osCreateRegion
- **Import**: osCreateRegion from <EXTERNAL>
- **Description**: Creates a memory region for allocation
- **Usage**: Memory management setup

### __udivdi3
- **Import**: __udivdi3 from <EXTERNAL>
- **Description**: 64-bit unsigned integer division
- **Usage**: Large number arithmetic

### osJamMesg (duplicate)
- **Import**: osJamMesg from <EXTERNAL>
- **Description**: High-priority message sending
- **Usage**: Urgent system communications