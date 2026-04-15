# Multi-Beam Acoustic Doppler Velocity Log (DVL) for Shipborne Deployment

## 3. System Description

The proposed system is a multi-beam Acoustic Doppler Velocity Log (DVL) intended for shipborne installation and real-time velocity measurement in marine environments. The instrument determines vessel motion by transmitting acoustic energy into the water and estimating Doppler frequency shifts in the returned echoes. Depending on the selected operating mode, the reference surface may be the seabed or suspended scatterers within the water column.

For shipboard use, the DVL must operate reliably under continuous vibration, variable salinity and temperature, hull-induced flow disturbances, and changing seabed reflectivity. The design therefore emphasizes robust transducer geometry, low-noise receive electronics, deterministic digital signal processing, and tight integration with vessel navigation sensors such as an Inertial Navigation System (INS).

The baseline architecture supports both bottom-referenced and water-referenced velocity measurements, with update rates suitable for navigation, dynamic positioning assistance, and motion-aware survey operations.

## 3.1 System Configurations

The DVL is organized into three major subsystems: the acoustic transducer array, the transmit/receive electronics, and the digital processing unit.

### 3.1.1 Acoustic Transducer Array

The acoustic front end uses a multi-beam Janus configuration with either three or four beams. In a Janus arrangement, the beams are symmetrically inclined away from the vertical axis so that radial velocity measurements from each beam can be combined to estimate surge, sway, and heave-related motion components. A four-beam arrangement is generally preferred for shipborne applications because it provides better redundancy, improved fault tolerance, and more robust estimation when one beam experiences signal degradation due to aeration, shadowing, or weak bottom return.

Key characteristics of the transducer array are:

- **Beam count:** 3 or 4 beams in Janus geometry
- **Tilt angle:** 20 to 30 degrees from the instrument axis
- **Operating band:** 300 kHz to 1 MHz, selected according to range and resolution requirements
- **Mechanical integration:** hull-mounted, gondola-mounted, or blister-mounted depending vessel layout and acoustic cleanliness requirements

The selected beam tilt angle is a compromise between vertical penetration and horizontal observability. Smaller tilt angles improve bottom detection in deeper water but reduce sensitivity to horizontal motion. Larger tilt angles improve horizontal velocity resolution but can reduce usable range and increase sensitivity to installation misalignment.

For marine deployment, the array housing should be pressure-tolerant, corrosion-resistant, and acoustically matched to seawater. The installation should minimize exposure to bubbles, cavitation, and boundary-layer turbulence, all of which can reduce signal-to-noise ratio and create intermittent dropouts.

### 3.1.2 Transmit/Receive Electronics

The transmit/receive chain generates the outgoing acoustic pulses, switches between transmit and receive intervals, amplifies low-level return signals, and conditions them for digital conversion.

The transmitter supports both:

- **Continuous Wave (CW) Doppler**, suitable for simpler implementations and steady-state velocity measurement
- **Pulsed Doppler**, preferred when range discrimination is required and when the system must separate returns from different depth cells or distinguish seabed echoes from water-column echoes

The transmit path typically includes:

- waveform generation and timing control
- pulse shaping and carrier synthesis
- a power amplifier matched to transducer impedance
- protection and switching circuitry to isolate the sensitive receive path during transmission

The receive path typically includes:

- low-noise preamplifier stage
- bandpass filtering centered on the acoustic carrier
- variable gain or time-varying gain to compensate for propagation loss
- anti-alias filtering
- high-resolution analog-to-digital conversion for each beam

Because returned Doppler signals may be weak relative to transmit power and ambient acoustic noise, the receiver chain must provide high dynamic range, stable gain, and low phase distortion. Channel-to-channel amplitude and phase matching are especially important because beam solution quality depends on the consistency of radial measurements across all beams.

### 3.1.3 Digital Processing Unit

The digital processing unit performs timing control, data acquisition, signal conditioning, Doppler estimation, navigation interfacing, and health monitoring. An FPGA and/or DSP-based architecture is recommended to meet deterministic real-time processing requirements while preserving flexibility for algorithm updates.

Core digital processing functions include:

- beam sequencing and transmit timing control
- coherent or non-coherent demodulation of received signals
- digital filtering and decimation
- Doppler frequency estimation from each beam
- range-gating for bottom-track and water-track operation
- beam quality assessment, outlier rejection, and confidence scoring
- coordinate transformation from beam coordinates to instrument and vessel frames
- timestamping and synchronization with the INS

The **velocity estimation engine** converts per-beam Doppler shifts into three-axis velocity estimates. In a shipborne system, this engine should also compensate for installation angles, sound-speed variation, and vessel attitude. When combined with heading, pitch, and roll data from the INS, the DVL can output velocity in instrument frame, vessel frame, or Earth-referenced coordinates.

The **INS interface** is a critical part of the system architecture. It enables:

- motion compensation for vessel attitude changes
- correction of beam geometry relative to the Earth frame
- time alignment between acoustic measurements and navigation data
- sensor fusion with inertial velocity estimates for smoother and more reliable navigation output

Typical digital outputs may include radial beam velocities, bottom-lock status, water-track cell velocities, quality metrics, altitude above bottom, and fused vessel velocity products.

## 3.2 Operation Modes

The system supports two primary operating modes: Bottom Track Mode and Water Track Mode. Mode selection may be manual, automatic, or blended depending on mission profile and environmental conditions.

### 3.2.1 Bottom Track Mode

In Bottom Track Mode, the DVL measures vessel velocity relative to the seabed. Acoustic pulses are transmitted toward the bottom, and the frequency shift of the bottom-return echoes is used to estimate motion over ground.

This mode is preferred when:

- the seabed is within acoustic range
- accurate seabed-relative navigation is required
- the vessel is operating in coastal, harbor, shelf, riverine, or moderate-depth survey environments

Bottom track provides the most direct estimate of true vessel motion relative to the Earth-fixed environment, assuming a stable and detectable bottom return. This makes it valuable for:

- survey vessel motion estimation
- dynamic positioning assistance
- dead reckoning stabilization
- aiding INS drift correction

However, performance depends strongly on bottom detectability. Soft sediment, steep slopes, weak backscatter, vegetation, or excessive altitude may degrade bottom lock. Aeration under the hull and severe sea state may also interrupt seabed tracking.

### 3.2.2 Water Track Mode

In Water Track Mode, the DVL measures velocity relative to scatterers suspended in the water column, such as plankton, sediment, bubbles, or microstructure. Instead of relying on a seabed echo, the processor estimates Doppler shift within one or more selectable range cells.

This mode is useful when:

- the seabed is outside the acoustic range envelope
- the vessel is operating in deep water
- current profiling or relative motion through the water is required
- bottom lock is temporarily unavailable

Water track is particularly important for maintaining navigation observability in deep or acoustically challenging regions. Because the measured velocity is relative to moving water rather than the Earth-fixed bottom, the result can differ from over-ground velocity in the presence of currents. For this reason, water-track output is often fused with INS, GNSS, or other navigation aids to estimate vessel motion robustly.

### 3.2.3 Mode Management

A shipborne DVL should support automatic transition logic between bottom track and water track. For example, the system may operate in bottom track while bottom-lock quality exceeds a threshold and revert to water track when seabed return power, correlation, or geometric consistency falls below a defined limit.

Recommended mode-management features include:

- bottom-lock confidence metric
- beam-wise quality flags
- automatic fallback to water track
- hysteresis to prevent rapid mode switching
- operator-selectable thresholds for altitude, range, and confidence

## 3.3 Performance Targets (Design Envelopes)

The following parameters define the intended design envelope for the baseline system. Actual achieved performance will depend on vessel integration quality, transducer frequency, beam geometry, environmental acoustics, and signal processing implementation.

### 3.3.1 Frequency

- **Operating frequency:** 300 kHz to 1 MHz

This frequency range supports multiple deployment tradeoffs:

- **Lower frequencies** provide longer range and better penetration, which is advantageous for bottom tracking in deeper water.
- **Higher frequencies** provide better Doppler sensitivity and finer spatial resolution, but at the cost of greater acoustic attenuation and therefore reduced maximum range.

System variants may therefore be optimized around specific use cases, such as long-range bottom lock at the lower end of the band or high-resolution shallow-water tracking at the upper end.

### 3.3.2 Velocity Accuracy

- **Velocity accuracy target:** +/-0.2%

This target applies to the measured velocity magnitude under nominal operating conditions and assumes proper calibration, stable bottom or water-column returns, and correct compensation for sound speed and installation alignment.

Achieving this level of accuracy requires attention to:

- beam angle calibration
- transducer alignment with vessel reference axes
- oscillator stability and timing accuracy
- receiver phase consistency
- motion compensation using INS attitude data
- sound-speed correction for temperature, salinity, and pressure

### 3.3.3 Range

- **Operational range:** 0.5 m to 200 m

The lower end of the range envelope supports close-in operation during shallow-water maneuvering or docking-related measurements, while the upper end supports moderate-depth bottom tracking or water-column interrogation depending on acoustic frequency and environmental loss.

Usable range is affected by:

- carrier frequency
- transmit power
- target backscatter strength
- seabed type and roughness
- ambient noise
- vessel speed and flow noise
- biofouling or installation-related acoustic blockage

For system specification purposes, the 200 m upper range should be treated as a best-case design envelope rather than a guaranteed performance point in all water conditions.

### 3.3.4 Update Rate

- **Update rate:** at least 1 Hz

An update rate of 1 Hz or greater is suitable for navigation aiding, low-speed maneuvering support, and general vessel motion monitoring. Higher update rates may be achieved at shorter ranges or with reduced averaging windows, though this may trade off against precision and signal robustness.

The processing architecture should be scalable so that update rate can be tuned based on:

- selected operation mode
- profiling depth or bottom range
- averaging interval
- desired noise performance
- host navigation system bandwidth

## 3.4 Design Considerations for Shipborne Deployment

Although the core sensing principle is common to many DVL platforms, shipborne deployment imposes additional engineering constraints that should be addressed at the system level.

### 3.4.1 Mechanical and Installation Considerations

- Mount the transducer array in an acoustically clean region away from propeller wash and bubble sweep-down.
- Maintain accurate alignment between the instrument frame and vessel reference frame.
- Design the housing and fairing to minimize turbulence and biofouling accumulation.
- Provide vibration-tolerant mounting and environmental sealing for long-duration marine operation.

### 3.4.2 Navigation Integration

- Synchronize DVL timestamps with INS and GNSS time bases.
- Support standard serial or Ethernet interfaces for navigation system integration.
- Output raw and processed observables so higher-level fusion systems can apply their own filtering logic.
- Preserve quality indicators such as correlation, amplitude, and beam-validity flags.

### 3.4.3 Error Sources

Principal error contributors include:

- sound-speed mismatch
- beam misalignment
- hull-induced flow distortion
- multipath reflections
- weak bottom reflectivity
- water-column inhomogeneity
- vessel vibration and aeration
- timing drift between acoustic and inertial subsystems

Error budgeting should explicitly account for these effects during system design and sea acceptance testing.

## 3.5 Summary

The proposed shipborne multi-beam DVL combines a Janus acoustic array, a low-noise transmit/receive chain, and an FPGA/DSP-based digital processor to provide real-time velocity measurements relative to either the seabed or the water column. With operating frequencies from 300 kHz to 1 MHz, a design range of 0.5 m to 200 m, velocity accuracy on the order of +/-0.2%, and an update rate of at least 1 Hz, the system is suitable for navigation aiding, survey support, and marine motion estimation. Successful implementation depends not only on acoustic design, but also on disciplined integration with the vessel structure, the INS, and the onboard navigation architecture.
