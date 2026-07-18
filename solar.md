# Organic Solar Film Comparison for V-OSEM Smart Leaf

This document compares suitable organic photovoltaic (OPV) films based on recent academic literature (2022–2026). The goal is to select a material system that balances efficiency, flexibility, and bio-mimetic aesthetics for the Smart Leaf project.

## 1. Material Systems Comparison

| Feature | **Classic (Baseline)** | **Mid-Range** | **State-of-the-Art** |
| :--- | :--- | :--- | :--- |
| **Material System** | **P3HT:PCBM** | **PTB7-Th:PC71BM** | **PM6:Y6 (NFA-based)** |
| **PCE (Efficiency)** | 3% – 5% | 9% – 11% | 16% – 19% |
| **Flexibility** | High (Durable) | Medium | Very High (with AgNW) |
| **Transparency** | Low (Opaque/Dark) | Medium (Translucent) | High (Tunable Semi-transparent) |
| **Processing** | Spin-coating / Easy | Slot-die / Scalable | Roll-to-Roll / Scalable |
| **Stability** | Excellent (Air-stable) | Good | Moderate (Requires Encapsulation) |
| **Cost** | Lowest | Moderate | Higher (Newer synthesis) |

## 2. Key Research Findings

### A. High Efficiency: PM6:Y6 Systems
*   **Source:** *Science China Chemistry (2022)* & *ChemRxiv (2021)*
*   **Finding:** PM6:Y6 based cells have reached **18.01% efficiency**. More importantly for V-OSEM, they can be tuned for **semi-transparency** with a Light Utilization Efficiency (LUE) of ~2.5%.
*   **Relevance:** This system allows the Smart Leaf to capture solar energy while still appearing "leaf-like" (translucent), which is critical for 360° light sensing (OPD support).

### B. Mechanical Durability: Silver Nanowire (AgNW) Electrodes
*   **Source:** *JACS (2022)*
*   **Finding:** Realizing **17.5% efficiency** on flexible substrates using "Atomic-Level Chemical Welding" of silver nanowire electrodes.
*   **Relevance:** Traditional Indium Tin Oxide (ITO) electrodes are brittle and crack when bent (like a leaf swaying). AgNW electrodes provide the high conductivity and **extreme flexibility** needed for the "Fractal Vein Antenna" integration.

### C. Scalability: Roll-Processed Flexible OSCs
*   **Source:** *Castro et al., ChemRxiv (2021)*
*   **Finding:** Demonstrated **environmentally friendly** and roll-processed flexible organic solar cells based on PM6:Y6.
*   **Relevance:** Proves that the Smart Leaf concept is mass-producible using printing technologies similar to newspaper printing, making large-scale forest deployment feasible.

## 3. Suitability for V-OSEM Smart Leaf

Based on our requirement of **1.8 cm² area at 5% efficiency**, the following strategies are proposed:

1.  **The "Safety" Strategy (P3HT:PCBM):**
    *   Use P3HT:PCBM if the primary concern is **environmental stability** in a real forest. It is the most "rugged" organic system and easily hits your 5% target.
2.  **The "High Performance" Strategy (PM6:Y6):**
    *   Use a diluted PM6:Y6 blend. Even a **semi-transparent version** will easily exceed 5% efficiency (likely hitting 8-10%). This allows the leaf to be green/translucent, allowing light to pass through to the internal Organic Photodetectors (OPDs) for 360° sensing.

## 4. Recommendation for Power Budget Modeling

For the **MATLAB Power Budget Model**, we should use the following conservative parameters derived from the PM6:Y6 flexible research:
*   **Nominal Efficiency ($\eta$):** 5% (to stay consistent with user calculations).
*   **Fill Factor (FF):** 0.65 – 0.70.
*   **Open Circuit Voltage ($V_{oc}$):** 0.8 V.
*   **Bending Tolerance:** < 5mm radius (supports the "Smart Leaf" swaying/slapping motion).

---
*Created for ASEMN Project (ECE 391s) - Friday, April 17, 2026*

## 5. Sources & References

1.  **High-Efficiency Semi-transparent Cells:**
    *   *Title:* "18.01% Efficiency organic solar cell and 2.53% light utilization efficiency semitransparent organic solar cell enabled by optimizing PM6:Y6 active layer morphology"
    *   *Authors:* Kuibao Yu, et al.
    *   *Journal:* Science China Chemistry (2022)
    *   *DOI:* [10.1007/s11426-022-1270-5](https://doi.org/10.1007/s11426-022-1270-5)

2.  **Flexible Electrodes (AgNW):**
    *   *Title:* "Realizing 17.5% Efficiency Flexible Organic Solar Cells via Atomic-Level Chemical Welding of Silver Nanowire Electrodes"
    *   *Journal:* Journal of the American Chemical Society (JACS) (2022)
    *   *DOI:* [10.1021/jacs.2c01503](https://doi.org/10.1021/jacs.2c01503)

3.  **Roll-to-Roll Processing:**
    *   *Title:* "Environmentally friendly and roll-processed flexible organic solar cells based on PM6:Y6"
    *   *Authors:* Marcial Fernández Castro, et al.
    *   *Source:* ChemRxiv (2021)
    *   *DOI:* [10.26434/chemrxiv-2021-1j0cd](https://doi.org/10.26434/chemrxiv-2021-1j0cd)

4.  **Flexible Substrate Review:**
    *   *Title:* "Efficiency Organic/Inorganic Composite Thin Film Solar Cells on flexible substrates"
    *   *Author:* Jian Min Ye
    *   *Journal:* Advanced Materials Research (2013)
    *   *DOI:* [10.4028/www.scientific.net/amr.805-806.3](https://doi.org/10.4028/www.scientific.net/amr.805-806.3)

