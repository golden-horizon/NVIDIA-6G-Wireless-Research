# 6G Wireless Communications Research

## 1. Project Overview

This project is part of my independent learning and research following my acceptance into the NVIDIA 6G Developer Program.

The objective is to understand the fundamental principles of electromagnetic propagation, wireless communication systems and the potential applications of artificial intelligence and cybersecurity in future 6G networks.

The project begins with mathematical modelling and Python simulations before progressing toward NVIDIA Sionna and NVIDIA Aerial Omniverse Digital Twin.

## 2. Research Objectives

- Understand electromagnetic wave propagation.
- Investigate the relationship between frequency, wavelength and signal strength.
- Compare wireless propagation at different frequencies.
- Understand antenna gain and directional communications.
- Investigate the impact of buildings on wireless signals.
- Simulate multipath propagation and interference.
- Explore AI applications in wireless communications.
- Investigate future 6G cybersecurity and network resilience.

## 3. Technologies

- Python
- NumPy
- Matplotlib
- Google Colab
- GitHub
- NVIDIA Sionna — planned
- NVIDIA Aerial Omniverse Digital Twin — planned

## 4. Mathematical Foundations

### 4.1. Electromagnetic Waves and Wavelength

Electromagnetic waves consist of oscillating electric and magnetic fields. They can propagate through a vacuum without requiring a physical medium.

The relationship between frequency and wavelength is:

$$
\lambda=\frac{c}{f}
$$

Where:

- $\lambda$ = Wavelength (m)
- $c$ = Speed of light (299,792,458 m/s)
- $f$ = Frequency (Hz)

| Frequency | Approximate wavelength |
|---|---:|
| 1 GHz | 30 cm |
| 3.5 GHz | 8.57 cm |
| 28 GHz | 1.07 cm |
| 100 GHz | 3 mm |

Increasing frequency decreases wavelength.

### 4.2. Signal Propagation Time

The time required for an electromagnetic signal to travel through a vacuum is:

$$
t=\frac{d}{c}
$$

Where:

- $t$ = Propagation time (s)
- $d$ = Distance (m)
- $c$ = Speed of light (m/s)

For a distance of 1,000 metres:

$$
t=\frac{1000}{299792458}
$$

The signal arrives after approximately 3.34 microseconds.

Electromagnetic waves of different frequencies travel at the same speed in a vacuum.

### 4.3. Free-Space Path Loss (FSPL)

Free-space path loss describes the reduction in received signal power relative to transmitted power for ideal isotropic antennas in free space.

$$
FSPL=20\log_{10}\left(\frac{4\pi df}{c}\right)
$$

Where:

- $FSPL$ = Free-space path loss (dB)
- $d$ = Distance (m)
- $f$ = Frequency (Hz)
- $c$ = Speed of light (m/s)

| Frequency | Path loss at 1 km |
|---|---:|
| 1 GHz | 92.45 dB |
| 3.5 GHz | 103.33 dB |
| 28 GHz | 121.39 dB |
| 100 GHz | 132.45 dB |

Higher frequencies experience greater free-space path loss when antenna gains remain equal.

![Free-Space Path Loss](images/5G%20and%206%20G%20signal%20propagation.png)

### 4.4. Decibels (dB)

Decibels express the logarithmic ratio between two quantities.

For power loss:

$$
L_{dB}=10\log_{10}\left(\frac{P_{tx}}{P_{rx}}\right)
$$

Where:

- $P_{tx}$ = Transmitted power (W)
- $P_{rx}$ = Received power (W)
- $L_{dB}$ = Power loss (dB)

| Power loss | Remaining power |
|---|---:|
| 0 dB | 100% |
| 3 dB | Approximately 50% |
| 10 dB | 10% |
| 20 dB | 1% |
| 30 dB | 0.1% |
| 40 dB | 0.01% |

Every additional 10 dB of loss reduces the remaining power by a factor of ten.

### 4.5. Power Measurement in dBm

Unlike dB, which expresses a ratio, dBm expresses absolute power relative to one milliwatt.

$$
P_{dBm}=10\log_{10}\left(\frac{P_W}{0.001}\right)
$$

| Power | dBm |
|---|---:|
| 10 W | 40 dBm |
| 1 W | 30 dBm |
| 100 mW | 20 dBm |
| 10 mW | 10 dBm |
| 1 mW | 0 dBm |
| 0.1 mW | -10 dBm |

Negative dBm represents power below one milliwatt, not negative energy.

### 4.6. Antenna Gain and Link Budget

A directional antenna concentrates electromagnetic energy in a particular direction rather than creating additional energy.

Antenna gain is measured in dBi, relative to an ideal isotropic antenna.

$$
P_{rx}=P_{tx}+G_{tx}+G_{rx}-FSPL
$$

Where:

- $P_{rx}$ = Received power (dBm)
- $P_{tx}$ = Transmitted power (dBm)
- $G_{tx}$ = Transmitter antenna gain (dBi)
- $G_{rx}$ = Receiver antenna gain (dBi)
- $FSPL$ = Free-space path loss (dB)

Example for a 100 GHz signal over 1 km:

$$
P_{rx}=30+20+20-132.45
$$

$$
P_{rx}=-62.45\text{ dBm}
$$

Directional antennas and beamforming can help compensate for high propagation losses.

![Received Signal Power](images/Recived%20Signal%20Power%20vs%20Distance.png)

### 4.7. Signal-to-Noise Ratio (SNR)

Signal-to-noise ratio measures the strength of a useful signal relative to unwanted noise.

$$
SNR_{dB}=P_{rx}-P_{noise}
$$

Where:

- $P_{rx}$ = Received signal power (dBm)
- $P_{noise}$ = Noise power (dBm)

Example:

$$
SNR=-62.45-(-90)=27.55\text{ dB}
$$

Conversion from decibels to a linear ratio:

$$
SNR_{linear}=10^{SNR_{dB}/10}
$$

Higher SNR generally improves communication reliability.

### 4.8. Shannon Channel Capacity

Shannon's capacity formula calculates the theoretical maximum information transmission rate of an ideal noisy communication channel.

$$
C=B\log_2(1+SNR_{linear})
$$

Where:

- $C$ = Channel capacity (bits/s)
- $B$ = Bandwidth (Hz)
- $SNR_{linear}$ = Linear signal-to-noise ratio

For a bandwidth of 1 GHz and an SNR of 27.55 dB, the theoretical capacity is approximately 9.15 Gbps.

Higher carrier frequencies may provide access to wider bandwidths, but carrier frequency and bandwidth are not the same.

### 4.9. Thermal Noise

Thermal noise originates from random thermal motion of charge carriers within electronic materials.

$$
N=kTB
$$

Where:

- $N$ = Thermal noise power (W)
- $k$ = Boltzmann constant ($1.380649\times10^{-23}$ J/K)
- $T$ = Absolute temperature (K)
- $B$ = Bandwidth (Hz)

Conversion to dBm:

$$
N_{dBm}=10\log_{10}\left(\frac{kTB}{0.001}\right)
$$

At 290 K with a bandwidth of 1 GHz, thermal noise is approximately -83.98 dBm.

Increasing bandwidth increases thermal noise as well as potential channel capacity.

### 4.10. Building Penetration Loss

Buildings and other physical obstacles can absorb, reflect and scatter electromagnetic waves.

The simplified link budget becomes:

$$
P_{rx}=P_{tx}+G_{tx}+G_{rx}-FSPL-L_{building}
$$

Where:

- $L_{building}$ = Additional building penetration loss (dB)

The following illustrative values were selected for the simulation:

| Frequency | Assumed building loss |
|---|---:|
| 3.5 GHz | 15 dB |
| 28 GHz | 25 dB |
| 100 GHz | 40 dB |

Actual penetration loss depends on material, thickness, frequency and angle of incidence.

![Building Penetration Loss](images/Impact%20of%20building%20penetration%20loss.png)

### 4.11. Multipath Propagation

A receiver may receive multiple copies of the same transmitted signal through direct and reflected paths.

The propagation delay difference is:

$$
\Delta t=\frac{d_{reflected}-d_{direct}}{c}
$$

For a direct path of 100 metres and a reflected path of 120 metres:

$$
\Delta t=\frac{120-100}{299792458}
$$

The reflected signal arrives approximately 66.71 nanoseconds after the direct signal.

### 4.12. Signal Phase and Interference

Direct signal:

$$
S_1=A_1\sin(\omega t)
$$

Reflected signal:

$$
S_2=A_2\sin(\omega t-\phi)
$$

Combined signal:

$$
S_{total}=S_1+S_2
$$

Angular frequency:

$$
\omega=2\pi f
$$

Where:

- $A_1$ = Direct signal amplitude
- $A_2$ = Reflected signal amplitude
- $\omega$ = Angular frequency (rad/s)
- $\phi$ = Phase difference (rad)
- $t$ = Time (s)

| Phase difference | Result for equal-amplitude waves |
|---|---|
| 0° | Maximum constructive interference |
| 90° | Partial reinforcement |
| 180° | Complete destructive interference |
| 360° | Maximum constructive interference |

Multipath interference can increase or decrease the received signal strength depending on the relative phase and amplitude of the arriving signals.

![Multipath Interference](images/Multipath%20Interference.png)

## 5. Practical Python Experiments

### Experiment 1 — Free-Space Path Loss

Comparison of signal propagation at three frequencies:

- 3.5 GHz
- 28 GHz
- 100 GHz

Simulation distance: 1 to 1,000 metres.

### Experiment 2 — Received Signal Power

Calculation and visualisation of received signal power using the link budget equation.

Simulation parameters:

| Parameter | Value |
|---|---:|
| Transmitter power | 30 dBm |
| Transmitter antenna gain | 20 dBi |
| Receiver antenna gain | 20 dBi |
| Maximum distance | 1,000 m |

### Experiment 3 — Building Obstruction

Comparison of unobstructed signal propagation with additional building penetration loss.

### Experiment 4 — Multipath Propagation

Calculation of arrival times and propagation delay between direct and reflected signals.

### Experiment 5 — Constructive and Destructive Interference

Simulation of electromagnetic waves with different phase differences using NumPy and Matplotlib.

## 6. Key Findings

- Electromagnetic waves propagate at the same speed in a vacuum regardless of frequency.
- Increasing frequency reduces wavelength.
- Increasing distance increases free-space path loss.
- Higher frequencies experience greater free-space path loss for equal antenna gains.
- Directional antennas can compensate for propagation losses.
- Wider bandwidth increases potential data capacity but also increases thermal noise.
- Buildings can attenuate and reflect electromagnetic waves.
- Multipath propagation introduces differences in signal arrival times.
- Signals may reinforce or cancel each other depending on phase and amplitude.

## 7. Model Limitations

The current experiments use simplified mathematical models rather than real-world electromagnetic measurements.

The simulations do not yet fully account for:

- Atmospheric absorption
- Rain attenuation
- Detailed building material properties
- Diffraction
- Diffuse scattering
- Receiver hardware imperfections
- Moving transmitters and receivers
- Real-world interference
- Complete 5G or 6G communication protocols

The selected frequencies are used for comparative research. The 100 GHz frequency is an experimental research example rather than an established universal 6G operating frequency.

## 8. Research Roadmap

- [x] NVIDIA 6G Developer Program membership
- [x] NVIDIA Cloud Account configuration
- [x] Electromagnetic propagation fundamentals
- [x] Mathematical wireless channel modelling
- [x] Free-space propagation simulation
- [x] Received signal power simulation
- [x] Building penetration loss modelling
- [x] Multipath propagation fundamentals
- [ ] NVIDIA Sionna integration
- [ ] Three-dimensional electromagnetic ray tracing
- [ ] NVIDIA Aerial Omniverse Digital Twin integration
- [ ] Wireless anomaly detection
- [ ] AI-driven interference analysis
- [ ] 6G cybersecurity and network resilience research

## 9. Research Resources

- [NVIDIA AI Aerial](https://developer.nvidia.com/topics/telecommunications/ai-aerial)
- [NVIDIA Aerial Omniverse Digital Twin](https://github.com/NVIDIA/aerial-omniverse-digital-twin)
- [NVIDIA Sionna](https://github.com/NVlabs/sionna)
- [NumPy Documentation](https://numpy.org/doc/)
- [Matplotlib Documentation](https://matplotlib.org/stable/)
- [Google Colab](https://colab.research.google.com/)

## 10. Project Status

Active independent learning and experimental development.

The initial phase focuses on understanding the physical and mathematical foundations of wireless communications through Python simulations.

Advanced GPU-accelerated simulations are planned, subject to access to compatible computing infrastructure.

## 11. Author

![Navid Ghobadpour](https://img.shields.io/badge/Author-Navid%20Ghobadpour-76B900?style=for-the-badge)

- Bachelor of Information Technology Student — Adelaide University
- NVIDIA 6G Developer Program Member
- Cybersecurity, Artificial Intelligence and Wireless Communications Research Interests

Sydney, Australia

---

Started: December 2026
