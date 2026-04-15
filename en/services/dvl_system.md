# Multi-Beam Acoustic Doppler Velocity Log (DVL) System

## 1. Introduction

A Doppler Velocity Log (DVL) is a precision underwater acoustic instrument that measures the velocity of a vessel relative to the seabed (bottom tracking) or a water mass (water tracking). The system exploits the Doppler shift of acoustic pulses reflected from scatterers—either the ocean floor or suspended particulate matter in the water column—to derive three-dimensional velocity vectors with sub-centimeter-per-second accuracy.

This document specifies a shipborne, multi-beam acoustic DVL designed for integration with Inertial Navigation Systems (INS) and other navigation aiding sensors. The design targets commercial hydrographic survey, offshore positioning, and naval navigation applications where GPS-denied or GPS-degraded underwater velocity measurements are required.

### 1.1 Applicable Standards

| Standard | Description |
|---|---|
| IEC 61023 | Maritime navigation — Doppler speed measuring equipment |
| IHO S-44 Ed. 6 | Standards for Hydrographic Surveys |
| IEEE 1525 | Definitions and Characterization of Digital Filters |
| MIL-STD-1553B | Digital Time Division Command/Response Multiplex Data Bus (optional interface) |
| NMEA 0183 / NMEA 2000 | Marine data communication protocols |

### 1.2 Coordinate Conventions

All velocity outputs are referenced to the instrument coordinate frame (ICF) unless transformed by the host INS. The ICF is defined as:

- **X-axis**: Forward (bow direction when hull-mounted)
- **Y-axis**: Starboard
- **Z-axis**: Downward (into the water column)

Velocities are reported in m/s. Positive X is forward, positive Y is starboard, positive Z is downward.

---

## 2. Theory of Operation

### 2.1 Doppler Principle

When an acoustic pulse of frequency \( f_0 \) is transmitted toward a target moving at a relative radial velocity \( v_r \), the received echo is shifted in frequency by:

\[
f_d = \frac{2 f_0 v_r}{c}
\]

where:
- \( f_d \) = Doppler frequency shift (Hz)
- \( f_0 \) = transmitted carrier frequency (Hz)
- \( v_r \) = radial velocity component along the beam axis (m/s)
- \( c \) = speed of sound in the medium (m/s)

The factor of 2 accounts for the two-way propagation path (transmit and receive). For a beam tilted at angle \( \theta \) from the vertical, the horizontal velocity component along the beam azimuth is:

\[
v_h = \frac{c \cdot f_d}{2 f_0 \sin(\theta)}
\]

### 2.2 Janus Configuration Geometry

A Janus-configuration DVL uses opposing beam pairs arranged symmetrically about the vertical axis. Each beam pair resolves one horizontal velocity component and a common vertical component. The standard configurations are:

**3-Beam Configuration (Phased Array)**
- Three beams equally spaced at 120° azimuth intervals
- Each beam tilted at angle \( \theta \) from vertical
- Resolves \( v_x \), \( v_y \), \( v_z \) with no beam redundancy
- More compact transducer geometry; suitable where space is constrained

**4-Beam Configuration (Classic Janus)**
- Four beams arranged in orthogonal pairs at 0°, 90°, 180°, 270° azimuth
- Each beam tilted at angle \( \theta \) from vertical
- Resolves \( v_x \), \( v_y \), \( v_z \) with one redundant measurement
- The fourth beam provides an error-detection degree of freedom (error velocity)

For a 4-beam Janus array with beams indexed 1–4 in the fore, starboard, aft, and port directions:

\[
v_x = \frac{c}{4 f_0 \sin\theta}(f_{d1} - f_{d3})
\]

\[
v_y = \frac{c}{4 f_0 \sin\theta}(f_{d2} - f_{d4})
\]

\[
v_z = \frac{c}{4 f_0 \cos\theta}(f_{d1} + f_{d2} + f_{d3} + f_{d4})
\]

The **error velocity** derived from the fourth beam acts as a built-in quality metric:

\[
v_{err} = \frac{c}{4 f_0 \sin\theta}(f_{d1} - f_{d2} + f_{d3} - f_{d4})
\]

When \( |v_{err}| \) exceeds a configurable threshold, the velocity solution is flagged as invalid, typically caused by beam blockage, multipath, or inhomogeneous flow.

### 2.3 Speed of Sound Sensitivity

Since the Doppler equation includes the speed of sound \( c \), accurate velocity measurement depends on correct sound speed estimation. A 1% error in \( c \) propagates directly to a 1% error in measured velocity. The system mitigates this through:

1. **Integrated sound speed sensor** (conductivity/temperature probe) at the transducer face for real-time \( c \) measurement
2. **Sound speed profile input** from external CTD casts for water-track mode corrections
3. **User-selectable fixed sound speed** override for controlled environments

---

## 3. System Architecture

### 3.1 Acoustic Transducer Array

#### 3.1.1 Transducer Construction

| Parameter | 3-Beam Config | 4-Beam Config |
|---|---|---|
| Element type | Piezoelectric ceramic (PZT-4 or PZT-8) | Piezoelectric ceramic (PZT-4 or PZT-8) |
| Array geometry | 120° azimuth spacing | 90° azimuth spacing (orthogonal pairs) |
| Tilt angle \( \theta \) | 20°–30° from vertical | 20°–30° from vertical |
| Beam width (-3 dB) | 2°–4° (frequency dependent) | 2°–4° (frequency dependent) |
| Side-lobe level | < -20 dB | < -20 dB |
| Operating depth rating | 0–50 m (hull-mounted) | 0–50 m (hull-mounted) |
| Material (housing) | Titanium Grade 5 or POM-C | Titanium Grade 5 or POM-C |

#### 3.1.2 Tilt Angle Selection Rationale

The tilt angle \( \theta \) controls the trade-off between horizontal velocity sensitivity and vertical range:

- **Smaller angles (20°)**: Higher vertical range capability for a given acoustic power budget. Better signal-to-noise ratio on the bottom return because the acoustic footprint is smaller and more concentrated. Reduced horizontal velocity sensitivity due to smaller \( \sin\theta \) denominator.
- **Larger angles (30°)**: Greater horizontal velocity sensitivity (larger Doppler shift per unit velocity). Increased acoustic footprint on the seabed, reducing the effect of bottom roughness on individual pings. Reduced maximum vertical range due to increased slant range.

The recommended default is **\( \theta = 30° \)** for general-purpose applications, providing the best balance of velocity precision and operational range.

#### 3.1.3 Beam Pattern Engineering

Each transducer element is designed to produce a narrow, well-controlled beam pattern. Key design constraints:

- **Main lobe beamwidth**: Determined by the ratio of transducer aperture diameter \( D \) to acoustic wavelength \( \lambda \): \( \theta_{-3dB} \approx 1.02 \frac{\lambda}{D} \) for a circular piston radiator.
- **Side-lobe suppression**: Achieved through amplitude shading (Hamming, Dolph-Chebyshev) applied across the aperture. Target: ≤ -20 dB relative to the main lobe peak.
- **Cross-talk isolation**: Inter-beam acoustic isolation of ≥ 40 dB to prevent Doppler contamination between adjacent beams.

#### 3.1.4 Mounting and Installation

The transducer array is designed for hull-mounted (through-hull or blister-mount) installation:

- **Through-hull mount**: Flush with the hull bottom. Requires a hull penetration and gate valve for dry-dock maintenance access. Eliminates protrusion drag but requires careful acoustic window design.
- **Blister mount**: External fairing bonded or bolted to the hull. Simpler installation but introduces hydrodynamic drag and potential flow noise at speed.
- **Gondola/Keel mount**: Suspended below the hull on a strut or keel. Positions the transducers below the hull boundary layer, reducing flow noise. Commonly used on research vessels.

All mounting configurations must account for vessel-specific alignment biases (pitch, roll, heading offsets) which are calibrated during installation and stored as a static rotation matrix.

### 3.2 Transmit/Receive Electronics

#### 3.2.1 Transmitter

| Parameter | Specification |
|---|---|
| Waveform types | Continuous Wave (CW), Coded Pulse (LFM chirp), Broadband pulse |
| Carrier frequency range | 300 kHz – 1 MHz (selectable per application) |
| Pulse length (CW) | 0.5 ms – 20 ms |
| Chirp bandwidth (LFM) | 10 kHz – 50 kHz |
| Source level | 200–220 dB re 1 µPa at 1 m |
| Power amplifier topology | Class-D half-bridge MOSFET, transformer-coupled to transducer |
| Transmit duty cycle | ≤ 10% (thermal limit dependent on housing) |
| Impedance matching | Tunable LC network per beam for maximum power transfer at operating frequency |

**CW Mode**: Transmits a tone burst of fixed frequency and known duration. Doppler shift is extracted from the phase or frequency difference between transmitted and received signals. Simplest implementation; best velocity precision at the cost of reduced range resolution.

**Coded Pulse (Broadband) Mode**: Transmits a linear frequency modulated (LFM) chirp or phase-coded pulse. Provides improved range resolution through pulse compression (matched filtering). Enables simultaneous bottom-track and water-track operation at the expense of slightly higher processing complexity. The pulse compression gain \( G_{pc} \) is:

\[
G_{pc} = B \cdot T
\]

where \( B \) is the chirp bandwidth (Hz) and \( T \) is the pulse duration (s). Typical values yield 15–25 dB of processing gain.

#### 3.2.2 Receiver

| Parameter | Specification |
|---|---|
| Receiver topology | Superheterodyne with digital IF sampling |
| Input bandwidth | Matched to transmit band (300 kHz – 1 MHz) |
| Noise figure | ≤ 5 dB |
| ADC resolution | 16-bit, 5 MSPS per channel |
| Dynamic range | ≥ 90 dB (instantaneous) |
| Time-Varied Gain (TVG) | 20 log R + 2αR compensation, programmable |
| Anti-aliasing filter | 8th-order Butterworth, cutoff at 0.45 × sampling rate |
| Channel count | 3 or 4 (one per beam) |

The receiver chain for each beam consists of:

1. **Transmit/Receive (T/R) switch**: High-voltage relay or PIN diode switch isolating the sensitive receiver from the high-power transmit pulse. Switching time < 10 µs. Isolation ≥ 60 dB.
2. **Low-Noise Preamplifier (LNA)**: Fixed-gain, low-noise amplifier located physically close to the transducer to minimize cable noise pickup. Gain: 20–40 dB. Noise figure: ≤ 3 dB.
3. **Band-pass filter**: Ceramic or SAW filter centered on the operating frequency. Bandwidth matched to the transmitted pulse bandwidth. Rejects out-of-band noise including ship machinery and propeller cavitation.
4. **Time-Varied Gain (TVG) amplifier**: Programmable gain amplifier that compensates for spreading loss and absorption loss as a function of time (range). Prevents near-field saturation while maintaining far-field sensitivity. Gain ramp follows \( 20 \log R + 2\alpha R \) where \( R \) is range and \( \alpha \) is absorption coefficient (dB/m).
5. **Analog-to-Digital Converter (ADC)**: Samples the IF or baseband signal. Minimum 16-bit resolution at ≥ 5 MSPS per channel. Feeds directly into the FPGA-based digital processing pipeline.

#### 3.2.3 Transmit/Receive Timing

The transmit/receive cycle follows a deterministic timing sequence:

```
|<--- Tx Pulse --->|<- Blanking ->|<---------- Rx Window ---------->|
|                  |              |                                  |
t=0             t=T_pulse    t=T_blank                          t=T_listen
```

- **Blanking interval** \( T_{blank} \): Dead time after transmit to allow T/R switch recovery and transducer ring-down. Typically 0.2–2 ms depending on frequency and transducer Q factor. Defines the minimum measurable range: \( R_{min} = \frac{c \cdot T_{blank}}{2} \).
- **Listen window** \( T_{listen} \): Duration of receive window determines maximum range: \( R_{max} = \frac{c \cdot T_{listen}}{2} \).
- **Ping interval** \( T_{ping} \): Total cycle time = \( T_{pulse} + T_{blank} + T_{listen} + T_{processing} \). Update rate is \( 1 / T_{ping} \).

### 3.3 Digital Processing Unit

#### 3.3.1 Hardware Platform

| Component | Specification |
|---|---|
| FPGA | Xilinx Kintex-7 (or equivalent) for real-time front-end processing |
| DSP / CPU | ARM Cortex-A9 dual-core or TI C6678 multi-core DSP |
| Memory | 512 MB DDR3 (FPGA fabric) + 1 GB DDR4 (CPU) |
| Storage | 32 GB eMMC for firmware, configuration, and data logging |
| Internal bus | AXI4 interconnect (FPGA ↔ CPU) |
| Power consumption | ≤ 25 W (entire processing unit) |

#### 3.3.2 FPGA Front-End Processing Pipeline

The FPGA implements the time-critical, high-throughput signal processing stages:

1. **Digital Down-Conversion (DDC)**: Mixes the digitized IF signal to baseband using a numerically controlled oscillator (NCO). Produces complex I/Q samples. Decimation filter reduces data rate to match Doppler processing bandwidth requirements.

2. **Matched Filtering / Pulse Compression**: In broadband mode, correlates the received signal with a stored replica of the transmitted waveform. Compresses the received chirp into a narrow pulse with processing gain \( G_{pc} \). Implemented as a frequency-domain fast convolution (overlap-save FFT method) for computational efficiency.

3. **Beamforming** (if phased-array transducer): Applies per-element time delays or phase weights to steer and form beams. For a fixed Janus array with discrete transducer elements, this stage reduces to per-channel matched filtering without spatial beamforming.

4. **Range-Gating**: Segments the receive window into discrete range bins. Bin width determines range resolution: \( \Delta R = \frac{c}{2B} \) (broadband) or \( \Delta R = \frac{c \cdot T_{pulse}}{2} \) (CW). Bottom-track mode selects the range bin with the strongest coherent return. Water-track mode selects configurable depth cells.

5. **Doppler Estimation Preprocessor**: For each range gate, computes the cross-spectral matrix or autocorrelation function across successive pings. Passes intermediate products to the CPU/DSP for final velocity estimation.

#### 3.3.3 Velocity Estimation Engine (CPU/DSP)

The CPU or DSP runs the higher-level velocity estimation algorithms:

**Narrowband (CW) Doppler Estimation:**
- **Pulse-pair (autocovariance) method**: Computes the complex autocorrelation at lag equal to the ping interval. The Doppler frequency is estimated from the phase angle of the autocorrelation coefficient:

\[
f_d = \frac{1}{2\pi T_{lag}} \arg\left[\sum_{n} s(n) \cdot s^*(n - N_{lag})\right]
\]

- Velocity ambiguity range: \( v_{max} = \frac{c}{4 f_0 T_{lag}} \). Select \( T_{lag} \) to ensure the expected velocity range falls within \( \pm v_{max} \).
- Standard deviation of single-ping velocity estimate: inversely proportional to \( \sqrt{BT} \) where \( B \) is bandwidth and \( T \) is observation time.

**Broadband Doppler Estimation:**
- Transmits a pair of coded pulses separated by a known lag time \( T_{lag} \).
- Cross-correlates the echoes from the two pulses within each range bin.
- The phase of the cross-correlation peak yields the Doppler shift with ambiguity extended by the short \( T_{lag} \).
- Provides approximately 10× improvement in single-ping precision over narrowband CW at the same range.

**Velocity Solution Assembly:**
- Combines Doppler estimates from all beams using the inverse of the beam geometry matrix to produce the 3-axis velocity vector \( [v_x, v_y, v_z]^T \).
- Applies speed-of-sound correction using the measured \( c \) at the transducer face.
- Computes error velocity (4-beam mode) for quality control.
- Applies configurable ensemble averaging (temporal smoothing) to reduce single-ping noise.

#### 3.3.4 INS Interface

The DVL provides velocity aiding data to an external Inertial Navigation System through the following interfaces:

| Interface | Protocol | Data Content | Update Rate |
|---|---|---|---|
| RS-422 (primary) | NMEA 0183 ($PDVL sentences) | 3-axis velocity, status, altitude, sound speed | 1–10 Hz |
| RS-422 (secondary) | Binary proprietary | Full velocity solution + per-beam diagnostics | 1–25 Hz |
| Ethernet (1000BASE-T) | UDP/TCP | All data fields, raw echo data (optional) | 1–25 Hz |
| 1PPS input | TTL pulse | Time synchronization trigger | 1 Hz |
| PTP (IEEE 1588v2) | Ethernet | Precision time synchronization | — |

**INS Aiding Message Content:**
- Timestamp (UTC, µs resolution, referenced to 1PPS or PTP)
- 3-axis velocity \( [v_x, v_y, v_z] \) (m/s, instrument frame)
- Per-beam validity flags
- Measurement mode (bottom-track / water-track)
- Figure of merit (estimated velocity standard deviation per axis)
- Altitude above bottom (bottom-track mode)
- Speed of sound at transducer (m/s)

---

## 4. Operational Modes

### 4.1 Bottom Track Mode

**Purpose**: Measures vessel velocity relative to the seabed with the highest possible accuracy.

**Principle**: The transmitted acoustic pulse reflects off the ocean floor. The strong, coherent bottom return provides a high-SNR Doppler measurement. Each beam independently measures the radial velocity component along its axis. The beam geometry matrix transforms these into the vessel velocity vector.

**Operating Envelope**:

| Parameter | Value |
|---|---|
| Minimum altitude | 0.5 m (limited by blanking interval) |
| Maximum altitude (300 kHz) | 200 m (soft sediment, calm conditions) |
| Maximum altitude (600 kHz) | 75 m |
| Maximum altitude (1 MHz) | 20 m |
| Velocity range | ±30 m/s (configurable via ambiguity settings) |
| Single-ping accuracy (1σ) | ±0.3 cm/s (at 200 m range, 300 kHz) |
| Long-term accuracy | ±0.1% of speed ±0.1 cm/s |

**Bottom Detection Algorithm**:
1. Compute the envelope of the matched-filtered echo for each beam.
2. Apply an adaptive threshold (e.g., 6 dB above noise floor) to identify the bottom return.
3. Validate that the detected range is consistent across all beams (within a configurable tolerance accounting for beam geometry and bottom slope).
4. If the bottom return is lost on one beam (e.g., due to hull obstruction or steep terrain), fall back to a 3-beam solution (4-beam systems only) with a degraded error-detection capability.

**Bottom Lock Indicator**: A real-time status flag indicates whether bottom track is locked. The flag transitions to "unlocked" when fewer than 3 beams detect a valid bottom return or when the error velocity exceeds the configured threshold.

### 4.2 Water Track Mode

**Purpose**: Measures vessel velocity relative to the water column. Used when the seabed is out of range, or when water-relative velocity is specifically required (e.g., for current profiling or dead-reckoning in deep water).

**Principle**: Acoustic pulses backscatter from particulate matter, plankton, and micro-turbulence in the water column. These volume scatterers produce a weaker, distributed return compared to the bottom echo. The Doppler shift of the volume backscatter within a defined depth cell represents the relative velocity between the vessel and the water mass at that depth.

**Operating Envelope**:

| Parameter | Value |
|---|---|
| Minimum cell range | 1 m from transducer |
| Maximum cell range | Limited by ambient noise and scatterer density; typically 30–60% of bottom-track range |
| Depth cell size | 1–20 m (configurable) |
| Number of depth cells | 1–128 (configurable) |
| Single-ping accuracy (1σ) | ±1–5 cm/s (scatterer-dependent, range-dependent) |
| Velocity range | ±30 m/s |

**Water-Track Processing**:
1. Divide the receive window into depth cells of user-specified thickness.
2. For each depth cell and each beam, estimate the Doppler shift using the pulse-pair autocovariance method or broadband cross-correlation.
3. Apply per-cell SNR thresholds to reject estimates from cells with insufficient backscatter.
4. Optionally average across multiple depth cells (weighted by SNR) to form a single water-track velocity estimate with improved precision.
5. Report the reference depth (center of the depth cell or weighted centroid) alongside the velocity to allow the INS to account for current shear.

**Limitations**: Water-track accuracy is fundamentally lower than bottom-track because volume backscatter is weaker and the velocity field may be non-uniform (shear). The system should automatically transition to bottom-track mode whenever a valid bottom return is detected.

### 4.3 Mode Switching and Fallback Logic

The system implements automatic mode management:

```
                    ┌─────────────────────┐
                    │   Bottom Track Mode  │ ← Preferred (highest accuracy)
                    │   (Seabed return)    │
                    └──────────┬──────────┘
                               │ Bottom lock lost
                               ▼
                    ┌─────────────────────┐
                    │   Water Track Mode   │ ← Fallback (reduced accuracy)
                    │   (Volume scatter)   │
                    └──────────┬──────────┘
                               │ Water track lost
                               ▼
                    ┌─────────────────────┐
                    │   No Valid Velocity   │ → Report status: NO_LOCK
                    │   (Coast / Hold Last)│
                    └─────────────────────┘
```

- **Auto-switch**: When bottom lock is lost for more than \( N \) consecutive pings (configurable, default 3), the system automatically switches to water-track mode.
- **Re-acquisition**: Bottom-track re-acquisition pings are interspersed periodically (every 5–10 s) during water-track operation to detect when the bottom comes back within range.
- **Manual override**: The operator can force a specific mode via the command interface.

---

## 5. Performance Specifications

### 5.1 Design Envelope Summary

| Parameter | Specification | Notes |
|---|---|---|
| Operating frequency | 300 kHz – 1 MHz | Selectable; lower frequency = longer range |
| Velocity accuracy | ±0.2% of measured speed ±0.1 cm/s | Bottom-track, after ensemble averaging |
| Velocity precision (1σ) | ≤ 0.3 cm/s per axis | Single-ping, bottom-track at 50 m |
| Range (bottom-track) | 0.5–200 m | At 300 kHz; see §4.1 for frequency-dependent range |
| Range (water-track) | 1–120 m | Scatterer-dependent |
| Update rate | 1–25 Hz | Configurable; limited by ping interval |
| Maximum vessel speed | ±30 m/s | Configurable ambiguity window |
| Beam configuration | 3-beam or 4-beam Janus | 4-beam recommended for error detection |
| Beam tilt angle | 20°–30° | Factory-set or field-adjustable |
| Operating depth (hull-mounted) | 0–50 m below surface | Transducer depth below waterline |

### 5.2 Accuracy Budget

The total velocity measurement error is composed of several independent sources:

| Error Source | Magnitude | Mitigation |
|---|---|---|
| Doppler estimation noise | ±0.1–0.3 cm/s (1σ) | Ensemble averaging, broadband waveforms |
| Speed of sound error | 0.1% per 1.5 m/s \( \Delta c \) | Integrated SV sensor, real-time correction |
| Beam alignment error | 0.05% per 0.1° misalignment | Factory calibration, patch test |
| Transducer tilt bias | Scale factor error | Installation alignment calibration |
| Near-field effects | Range-dependent bias at short range | Blanking interval, minimum range setting |
| Multipath | Sporadic outliers in shallow water | Error velocity screening, temporal median filter |
| Flow disturbance (hull) | Bias at high speed due to hull wake | Gondola mounting, CFD-optimized fairing |

### 5.3 Frequency vs. Range Trade-off

| Operating Frequency | Wavelength (λ) | Max Bottom-Track Range | Max Water-Track Range | Beam Width (4 cm aperture) |
|---|---|---|---|---|
| 300 kHz | 5.0 mm | ~200 m | ~120 m | ~7.2° |
| 600 kHz | 2.5 mm | ~75 m | ~45 m | ~3.6° |
| 1 MHz | 1.5 mm | ~20 m | ~12 m | ~2.1° |

Higher frequencies provide finer spatial resolution and narrower beams (reducing side-lobe contamination) at the cost of increased absorption loss and shorter range. The absorption coefficient \( \alpha \) increases roughly as \( f^2 \) in seawater, dominating the range budget above 300 kHz.

---

## 6. Signal Processing Details

### 6.1 Spectral Doppler Estimation

For CW pulses, the Doppler frequency can be estimated via spectral analysis:

1. Window the received echo segment (Hann or Kaiser window, sidelobe level ≤ -60 dB).
2. Compute the FFT (zero-padded to 4× the data length for frequency interpolation).
3. Locate the spectral peak near the expected Doppler shift.
4. Refine the peak frequency using parabolic interpolation on the log-magnitude spectrum.
5. Convert the peak frequency to radial velocity.

This method is used primarily as a diagnostic and coarse-acquisition tool. The pulse-pair method (§3.3.3) is preferred for production velocity output due to its lower computational cost and well-understood statistical properties.

### 6.2 Ensemble Averaging

Single-ping velocity estimates are inherently noisy. The system supports configurable ensemble averaging to trade update rate for precision:

\[
\sigma_{ensemble} = \frac{\sigma_{single}}{\sqrt{N_{pings}}}
\]

| Ensemble Size (pings) | Effective Update Rate (at 10 Hz ping rate) | Precision Improvement |
|---|---|---|
| 1 | 10 Hz | 1× |
| 5 | 2 Hz | 2.2× |
| 10 | 1 Hz | 3.2× |
| 25 | 0.4 Hz | 5× |

The default configuration targets **≥ 1 Hz** effective update rate with ensemble sizes of 5–10 pings, providing a precision improvement of 2–3× over single-ping estimates.

### 6.3 Outlier Rejection

Before ensemble averaging, individual ping estimates are screened using:

1. **Error velocity threshold** (4-beam only): Reject pings where \( |v_{err}| > k \cdot \sigma_{expected} \), with \( k = 3 \) as default.
2. **Velocity rate-of-change limit**: Reject pings where the velocity change from the previous valid ping exceeds a physically plausible acceleration limit (configurable, default 5 m/s²).
3. **Per-beam SNR threshold**: Reject individual beam measurements below a minimum signal-to-noise ratio (default 15 dB).
4. **Median filter**: Apply a running median filter (window length 5) before ensemble averaging to suppress isolated outliers without biasing the mean.

---

## 7. Environmental and Mechanical Specifications

### 7.1 Environmental

| Parameter | Specification |
|---|---|
| Operating temperature (electronics) | -10 °C to +55 °C |
| Operating temperature (transducer) | -2 °C to +35 °C (seawater) |
| Storage temperature | -40 °C to +70 °C |
| Humidity | 0–95% non-condensing (electronics enclosure) |
| EMC compliance | MIL-STD-461G (RE102, CE102) / EN 60945 |
| Shock | MIL-STD-810H, Method 516.8 (40 g, 11 ms) |
| Vibration | MIL-STD-810H, Method 514.8 (Category 4, shipboard) |

### 7.2 Mechanical

| Parameter | Transducer Head | Electronics Unit |
|---|---|---|
| Dimensions | Ø 200 mm × 150 mm (typical, 300 kHz 4-beam) | 300 mm × 200 mm × 100 mm (2U half-rack) |
| Weight (in air) | 8 kg | 5 kg |
| Weight (in water) | 3.5 kg | N/A (dry-mounted) |
| Cable | Polyurethane-jacketed, oil-filled, 20 m standard | — |
| Connector | SubConn MCBH-8-MP (or equivalent wet-mate) | MIL-DTL-38999 Series III |
| Pressure rating | 50 bar (500 m depth; overspec for hull-mount applications) | — |

### 7.3 Power

| Parameter | Specification |
|---|---|
| Input voltage | 18–36 VDC (nominal 24 VDC) |
| Power consumption (transmitting) | 30–50 W (frequency and duty-cycle dependent) |
| Power consumption (standby) | 5 W |
| Power consumption (processing only) | 15 W |
| Inrush current limiting | Soft-start circuit, inrush < 2× steady-state |

---

## 8. Calibration and Installation

### 8.1 Factory Calibration

Each unit undergoes factory calibration including:

1. **Beam angle verification**: Measure actual beam tilt angles using a calibrated acoustic test tank. Record deviations from nominal and program correction coefficients into the unit's configuration memory.
2. **Beam pattern measurement**: Full 2D beam pattern measurement in the far field to verify beamwidth, side-lobe level, and beam pointing accuracy.
3. **Transmit power calibration**: Measure the actual source level at 1 m for each beam. Verify uniformity across beams (≤ 1 dB variation).
4. **Receiver channel matching**: Verify gain and phase matching across all receiver channels. Maximum inter-channel gain mismatch: ≤ 0.5 dB. Maximum inter-channel phase mismatch: ≤ 2°.
5. **Sound speed sensor calibration**: Calibrate the integrated speed-of-sound sensor against a reference CTD in a temperature-controlled bath.

### 8.2 Installation Alignment (Patch Test)

After hull installation, a patch test is performed to determine the rotational offsets between the DVL instrument frame and the vessel reference frame:

| Alignment Parameter | Patch Test Procedure |
|---|---|
| **Heading offset (gyro-compass)** | Run reciprocal lines over a known feature. The heading bias manifests as a position error proportional to distance traveled. |
| **Pitch offset** | Run opposing lines at different speeds. A pitch bias produces a speed-dependent along-track error. |
| **Roll offset** | Run parallel lines with lateral offset. A roll bias produces a systematic cross-track velocity error. |
| **Time delay (latency)** | Run lines at varying speeds. Latency produces a speed-proportional along-track error similar to pitch bias; separate by analyzing multiple speed runs. |

Alignment parameters are stored in the unit configuration and applied in real-time to all velocity outputs.

---

## 9. Data Interfaces and Output Formats

### 9.1 NMEA 0183 Output

The system outputs standard NMEA 0183 sentences on the RS-422 serial port:

| Sentence | Content |
|---|---|
| `$VDVBW` | Dual ground/water speed (longitudinal and transverse) |
| `$VDVTG` | Track made good and ground speed |
| `$PDVL,VEL` | Proprietary: 3-axis velocity, mode, validity, FOM |
| `$PDVL,ALT` | Proprietary: altitude above bottom per beam |
| `$PDVL,SOS` | Proprietary: measured speed of sound |
| `$PDVL,STA` | Proprietary: system status, BITE results |

### 9.2 Binary Protocol

A high-rate binary protocol is available over RS-422 or Ethernet for INS integration:

| Field | Type | Bytes | Description |
|---|---|---|---|
| Sync | uint16 | 2 | 0x7F7F |
| Message ID | uint8 | 1 | Message type identifier |
| Timestamp | uint64 | 8 | Microseconds since epoch (UTC) |
| Velocity X | float32 | 4 | Forward velocity (m/s) |
| Velocity Y | float32 | 4 | Starboard velocity (m/s) |
| Velocity Z | float32 | 4 | Downward velocity (m/s) |
| Velocity Error | float32 | 4 | Error velocity (m/s), 4-beam only |
| Altitude | float32 | 4 | Mean altitude above bottom (m) |
| FOM X | float32 | 4 | Figure of merit, X axis (m/s, 1σ) |
| FOM Y | float32 | 4 | Figure of merit, Y axis (m/s, 1σ) |
| FOM Z | float32 | 4 | Figure of merit, Z axis (m/s, 1σ) |
| Sound Speed | float32 | 4 | Speed of sound at transducer (m/s) |
| Mode | uint8 | 1 | 0 = BT, 1 = WT, 2 = No Lock |
| Beam Status | uint8 | 1 | Per-beam valid flags (bitmask) |
| Checksum | uint16 | 2 | CRC-16/CCITT over all preceding fields |

### 9.3 Ethernet Interface

The Ethernet interface supports:

- **UDP broadcast**: Continuous streaming of velocity data at full update rate. Lightweight, no connection overhead.
- **TCP command/control**: Configuration and diagnostic commands. Reliable, connection-oriented.
- **Raw data streaming** (optional): Full-rate digitized echo data for external post-processing or recording. Data rate: ~2 MB/s per beam at 5 MSPS, 16-bit.

---

## 10. Built-In Test and Diagnostics

### 10.1 Continuous Monitoring (BITE)

The system performs continuous built-in test evaluation:

| Test | Interval | Failure Criteria |
|---|---|---|
| Transmit power monitor | Every ping | Output < 80% of calibrated level |
| Receiver noise floor | Every ping | Noise > 10 dB above baseline |
| Temperature sensor | 1 Hz | Reading outside -10 °C to +70 °C |
| Supply voltage | 1 Hz | Outside 16–38 VDC |
| FPGA watchdog | Continuous | Heartbeat timeout > 100 ms |
| CPU health | 1 Hz | Load > 90% sustained for > 10 s |
| Sound speed sensor | 1 Hz | Reading outside 1400–1600 m/s |

### 10.2 Diagnostic Outputs

The system can output diagnostic data on request:

- **Per-beam echo amplitude profiles**: Time-series of received signal strength for each beam (useful for bottom characterization and troubleshooting).
- **Per-beam Doppler spectra**: Frequency-domain representation of the Doppler return (useful for identifying multipath, interference, or signal quality issues).
- **Velocity time series**: Raw single-ping velocity estimates before ensemble averaging (useful for statistical analysis).
- **Status log**: Timestamped record of all BITE events, mode transitions, and configuration changes.

---

## 11. Operational Considerations

### 11.1 Acoustic Interference Mitigation

In multi-sensor installations, acoustic interference from other sonar systems (echo sounders, ADCP, multibeam) can corrupt DVL measurements. Mitigation strategies include:

- **Frequency separation**: Select a DVL operating frequency that does not overlap with other installed sonars.
- **Time-division multiplexing (TDMA)**: Synchronize ping timing across all acoustic systems using a common 1PPS trigger and a TDMA schedule. Each system transmits in a non-overlapping time slot.
- **Blanking on external trigger**: Configure the DVL to blank its receiver during the transmit pulse of an adjacent sonar, using an external trigger input.

### 11.2 Vessel Speed and Sea State Effects

| Condition | Impact | Mitigation |
|---|---|---|
| High vessel speed (> 15 kn) | Flow noise at transducer face; Doppler ambiguity | Recessed mount or gondola; broadband mode to extend ambiguity |
| Heavy sea state | Rapid pitch/roll changes between pings | Increase ping rate; short ensemble windows; INS attitude compensation |
| Air entrainment (bubbles) | Signal blockage, acoustic scattering | Mount below bubble layer; use bubble-screen avoidance algorithms |
| Shallow water (< 2 m) | Multipath contamination, near-field effects | Increase blanking; reduce pulse length; multipath detection algorithms |

### 11.3 Data Quality Indicators

The system provides the following real-time quality metrics in every output message:

- **Figure of Merit (FOM)**: Estimated 1σ standard deviation of the velocity estimate per axis. Lower is better. Typical good-quality FOM: < 0.5 cm/s.
- **Beam validity flags**: Per-beam boolean indicating whether the beam produced a valid Doppler estimate.
- **Mode indicator**: Current operating mode (BT/WT/No Lock).
- **Error velocity**: Measure of internal consistency (4-beam only). Should be near zero in homogeneous flow.
- **Altitude**: Distance from transducer face to seabed along the vertical axis (bottom-track mode only).
- **Signal-to-Noise Ratio**: Per-beam SNR of the bottom or volume return.
