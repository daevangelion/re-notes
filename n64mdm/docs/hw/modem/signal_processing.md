# N64 Modem Signal Processing

This document describes the signal processing algorithms implemented in the N64 Modem ASIC, based on reverse-engineered DSP functions.

## Digital Signal Processing Core

### FFT Implementation
- **four1()**: Radix-2 FFT algorithm for frequency domain analysis
- **realft()**: Real-valued FFT for efficient processing of real signals
- **window()**: Hamming window application for spectral analysis

### Applications
- **L_receive()**: FFT-based signal analysis for line probing
- **Tone Detection**: Frequency domain analysis for DTMF/call progress tones
- **Equalization**: Frequency response compensation

## Modulation/Demodulation

### V.34 Constellations
- **QAM Modulation**: Adaptive constellations (16-1024 points)
- **Trellis Coding**: 4D trellis for error correction
- **Precoding**: Transmitter precoding for echo cancellation

### Symbol Processing
- **transmit_data()**: Symbol generation with scrambling and mapping
- **receive_data()**: Symbol recovery with equalization and decoding

## Filtering and Equalization

### Adaptive Equalizer
- **Fractionally Spaced Equalizer**: 64-tap FSE for channel compensation
- **Decision Feedback Equalizer**: DFE for ISI removal
- **Blind Equalization**: CMA (Constant Modulus Algorithm) startup

### Echo Cancellation
- **Adaptive Filters**: LMS algorithm for echo removal
- **Double-Talk Detection**: Full-duplex echo cancellation
- **Non-Linear Processing**: NLP for residual echo suppression

## Synchronization

### Carrier Recovery
- **PLL (Phase-Locked Loop)**: Carrier phase tracking
- **Frequency Offset Estimation**: Automatic frequency correction
- **VCO (Voltage Controlled Oscillator)**: Digital PLL implementation

### Timing Recovery
- **Gardner Algorithm**: Symbol timing extraction
- **Interpolation Filters**: Fractional delay compensation
- **Clock Recovery**: Baud rate synchronization

## Noise Processing

### AGC (Automatic Gain Control)
- **RMS-Based AGC**: Signal level normalization
- **Hangover Control**: Attack/decay time management
- **Dynamic Range**: 40dB+ control range

### Signal Conditioning
- **DC Removal**: High-pass filtering for DC offset
- **Pre-emphasis/De-emphasis**: Frequency response shaping
- **Notch Filtering**: Specific frequency rejection

## Tone Generation/Detection

### DTMF Generation
- **Dual-Tone Synthesis**: Sine wave addition for keypad tones
- **Phase Continuity**: Smooth transitions between tones
- **Level Control**: Programmable output levels

### Call Progress Detection
- **Goertzel Filters**: Efficient DFT for tone detection
- **Pattern Recognition**: Sequence validation for ringback/busy
- **Adaptive Thresholds**: SNR-based detection levels

## Data Scrambling/Descrambling

### V.34 Scrambler
- **Self-Synchronizing**: 23-bit polynomial scrambling
- **Frame Synchronous**: Reset on frame boundaries
- **Differential Encoding**: Additional error protection

### V.42 Scrambler
- **HDLC Scrambling**: 16-bit polynomial for transparency
- **Zero Insertion**: Bit stuffing for synchronization

## Implementation Details

### Fixed-Point Arithmetic
- **16-bit Processing**: Most operations use 16-bit fixed-point
- **Scaling**: Automatic scaling to prevent overflow
- **Precision**: 12-15 bits of mantissa for accuracy

### Memory Usage
- **Circular Buffers**: Efficient delay line implementation
- **In-Place Processing**: Memory-efficient algorithms
- **Cache Optimization**: Data locality for performance

### Real-Time Constraints
- **Sample Rate**: 8000-24000 samples/second
- **Latency**: <10ms end-to-end delay
- **CPU Load**: Optimized for MIPS R4300i performance

## Algorithm Parameters

### V.34 Specific
- **Carrier Frequencies**: 1800/1920 Hz (half-duplex), 1800 Hz (full-duplex)
- **Symbol Rates**: 2400-3429 baud
- **Equalizer Length**: 64 taps
- **Echo Canceler**: 128 taps

### Filter Coefficients
- **Cosine Tables**: Pre-computed for efficiency
- **Window Functions**: Hamming window for FFT
- **FIR Filters**: Symmetric coefficients for linear phase

## Performance Metrics

### Modulation Accuracy
- **EVM (Error Vector Magnitude)**: <3% for clean channels
- **SNR Requirements**: 30dB+ for reliable operation
- **BER (Bit Error Rate)**: 10^-6 target

### Convergence Times
- **Equalizer**: <1 second
- **Echo Canceler**: <500ms
- **Timing Recovery**: <100ms

### Robustness
- **Impulse Noise**: 10V peak tolerance
- **Frequency Offset**: ±10Hz correction range
