# Summary Tables: Methods and Designs Comparison

The following tables summarize and compare the methods, designs, and technologies reviewed in the literature for the Autonomous Smart Environmental Monitoring Node (ASEMN).

## Table 1: Comparison of IoT Wireless Communication Protocols
*Source: "Resource Management for Massive Internet of Things in IEEE 802.11ah WLAN" (sensors-22-09509.pdf)*

| Feature | IEEE 802.11ah (Wi-Fi HaLow) | LoRaWAN | NB-IoT | Bluetooth Low Energy (BLE) | ZigBee |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Spectrum** | Sub-GHz | Sub-GHz (868/915 MHz) | Sub-GHz | 2.4 GHz (ISM) | 2.4 GHz (ISM) |
| **Bandwidth** | 1–16 MHz | 125/250/500 kHz | 180 kHz | 2 MHz | 5 MHz |
| **Data Rate** | 150 Kbps up to ~86 Mbps | 300 bps – 50 Kbps | ~250 Kbps | 1–2 Mbps | 10–250 Kbps |
| **Range** | ~1000 m (1 km) | Up to 20 km | Up to 15 km | ~30 m | ~100 m |
| **Power Consumption** | Low (Features TWT, RAW) | Extremely Low | High | Low | Low |
| **Topology** | Star | Star | Cellular | Star / Mesh | Mesh |
| **Best For** | High data rate, medium distance | Long distance, low data rate | Long distance, cellular infrastructure | Short distance, low power | Short distance, mesh networking |

---

## Table 2: Comparison of Optical Filtering Methods for UV Detection
*Source: "The Ultraviolet Index Is Well Estimated by the Terrestrial Irradiance at 310 nm" (sensors-21-05528.pdf)*

| Filter Design / Detector Type | Median Error (%) | Accuracy (at 10% Tolerance) | Suitability for ASEMN (Smart Leaf) |
| :--- | :--- | :--- | :--- |
| **Ideal Erythema Action Spectrum (EAS)** | 0% | 100% | Theoretical baseline; difficult and expensive to manufacture physically. |
| **Narrow Band (310 ± 0.5 nm)** | 6% | 66% | **High:** Excellent balance of accuracy and simplicity. A single photodiode with this filter accurately estimates UVI. |
| **Silicon Carbide (Bare)** | 27% | 23% | **Low:** Broad sensitivity leads to higher error rates compared to narrow-band designs. |
| **Broad Band (300 to 400 nm)** | 33% | 19% | **Low:** Susceptible to significant variations due to atmospheric scattering and different UV-A/UV-B ratios. |
| **Commercial Example (VEML6075)** | 30% | 21% | **Moderate:** Off-the-shelf but less accurate than a custom 310 nm narrow-band implementation. |

---

## Table 3: ADC Parameters and Signal Quality Metrics
*Source: "Lecture 14: Digital-to-Analog and Analog-to-Digital Converters Basics" (ite_lec_14.pdf) & "Modelling and analysis of ultraviolet radiation data..." (paper12.pdf)*

| Metric / Parameter | Description | Impact on ASEMN Design |
| :--- | :--- | :--- |
| **Resolution (N Bits)** | Defines the number of discrete digital levels (e.g., ESP32 uses 12-bit = 4096 levels). | Higher resolution decreases quantization error but may increase power consumption. 12-bit is sufficient for environmental sensing. |
| **Quantization Error** | The difference between the actual analog value and its digital representation ($\Delta$). | Determines the smallest detectable change in the environment (e.g., slight UV variations). |
| **SQNR (Signal-to-Quantization Noise Ratio)** | Calculated as $6.02N + 1.76$ dB. Ratio of signal power to quantization noise power. | Defines the theoretical maximum signal fidelity for a given ADC resolution. |
| **DNL (Differential Non-Linearity)** | Deviation of an actual step size from the ideal 1 LSB step size. | If DNL < -1 LSB, "missing codes" occur, causing the node to skip specific environmental measurement values. |
| **INL (Integral Non-Linearity)** | Cumulative sum of DNL; deviation of the transfer function from the ideal straight line. | Contributes to absolute measurement error across the full sensing range. |
| **ENOB (Effective Number of Bits)** | The actual resolution of the ADC when considering all noise and distortion (SINAD). | In practical noisy environments (like a forest canopy), a 12-bit ADC might perform with an ENOB of 10 or 11 bits. |

---

## Table 4: Signal Conditioning Circuit Topologies (TIA)
*Source: "Transimpedance Amplifier for Noise Measurements in Low-Resistance IR Photodetectors" (applsci-13-09964.pdf)*

| Topology / Component | Characteristics | Noise Profile | Application in ASEMN |
| :--- | :--- | :--- | :--- |
| **Monolithic MOSFET Op-Amp** | Standard operational amplifier with MOSFET inputs. | High low-frequency (flicker) voltage noise. | Not ideal for ultra-low noise requirements or low-impedance sensors. |
| **Monolithic BJT Op-Amp** | Standard operational amplifier with BJT inputs. | Low voltage noise, but high current noise. | Useful for low-impedance sources but limited by current noise. |
| **Hybrid (Discrete JFET + BJT Op-Amp)** | Custom design combining a low-noise discrete JFET pair (e.g., IF3602) with a BJT op-amp. | **Ultra-Low:** Minimizes both voltage and current noise at low frequencies. | **Highly Recommended:** Ideal for accurately measuring small currents from organic photodetectors in the "Smart Leaf" while rejecting DC offset. |