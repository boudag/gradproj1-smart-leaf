# ASEMN: Autonomous Smart Environmental Monitoring Node
## Project Context & Objectives
This project is for the **ECE 391s: Graduation Studies ELCE (Spring 2026)** course at Ain Shams University, Faculty of Engineering.

### Why this Project?
The goal is to design a conceptual **Autonomous Smart Environmental Monitoring Node (ASEMN)** capable of:
1.  **Sensing**: Collecting environmental data (pollution, UV, light, etc.).
2.  **Processing**: Conditioning and analyzing signals locally.
3.  **Transmission**: Sending data wirelessly to a remote station.

### Selected Application: V-OSEM (Vegetation-Overlayed Smart Environmental Monitoring)
We have chosen a **Bio-mimetic "Smart Leaf"** scenario to ensure the design is "real-world" and technically challenging across all four required specializations:
-   **Optics**: Flexible **Organic Photodetectors (OPD)** printed on film for 360° light and UV sensing.
-   **Electronics**: Hybrid energy harvesting (**TENG** for rain/wind + **TOPV** for solar) and **Transimpedance Amplifiers (TIA)** for low-noise signal conditioning.
-   **Electromagnetics**: **Bionic Fractal Vein Antennas** that mimic natural leaf patterns for multi-band flexible connectivity.
-   **Communications**: **Bluetooth Mesh** for ultra-low power, multi-hop "leaf-to-leaf" data transmission in dense forest canopies, utilizing a multi-tiered gateway architecture.

### Current Status
- [x] Application selection (V-OSEM Smart Leaf).
- [x] Optical subsystem definition (Flexible Organic Photodetectors).
- [x] Communication protocol selection (Bluetooth Mesh).
- [x] Power harvesting strategy (Hybrid TENG + TOPV).
- [x] Antenna design concept (Bionic Fractal Vein).
- [x] Signal Conditioning Selection (TIA selected).
- [x] MATLAB Signal Conditioning Simulation: Front-end modeling and noise analysis for high-capacitance organic sensors (`matlab-runner` & `optics-calc` engines installed & verified).
- [ ] Power Budget Modeling: Integrating TENG and TOPV harvesting data into the system model.
- [ ] Technical Design Report (Pending).

### Research & Literature Review Stack
- **Academic MCP**: Use for finding peer-reviewed papers on OPDs, TENGs, and Bluetooth Mesh (`/find-paper` skill integrated).
- **GitHub MCP**: Use for finding reference implementations and documentation.
- **Google Workspace CLI (gws)**: Use for managing project files, emails, and calendar events.
- **Security**: GitHub PAT and GWS tokens have expirations; remind user if authentication fails.
- **Protection**: `.env` is ignored and restricted (`chmod 600`).

## Engineering & Research Automation Suite (Installed Skills & Servers)
We have downloaded and installed the industrial-grade PyPI libraries (`sympy`, `mcp` SDK, `fastapi`, `uvicorn`) along with 6 custom local execution engines to automate the V-OSEM Graduation Project without burning idle tokens or bandwidth:

1. **`/find-paper` (Literature Search Skill)**:
   - **Path**: `.agents/skills/find-paper/SKILL.md`
   - **Usage**: Type `/find-paper "Organic photodetector TIA"` in chat to search arXiv/Semantic Scholar on demand and download exact PDFs directly into `/mnt/d/asu/Junior/Spring26/GradProj1/downloads/`.
2. **`optics-calc` (SiPh & TIA Physics Numerical Engine)**:
   - **Path**: `.agents/skills/optics-calc/SKILL.md` (`siph_calc.py`)
   - **Usage**: Calculates closed-loop TIA $-3\text{dB}$ bandwidth, optimal feedback capacitance $C_F$, input-referred noise RMS, Ring Resonator FSR/$Q$-factor, and Grating Coupler angles using `scipy`, `numpy`, and `sympy`.
3. **`matlab-runner` (Simulation Execution Wrapper)**:
   - **Path**: `.agents/skills/matlab-runner/SKILL.md` (`run_matlab.py`)
   - **Usage**: Run `python3 .agents/skills/matlab-runner/run_matlab.py WP2_TIA_Simulation.m '{"RF": 150000}'` to override `.m` numerical parameters on the fly, execute via native MATLAB/Octave batch mode or high-precision Python emulation, and return clean JSON metrics.
4. **`siph-memory` (SQLite RAG & Simulation Store)**:
   - **Path**: `.agents/skills/siph-memory/SKILL.md` (`/home/a0112/Infrastructure/scripts/sqlite_siph_memory.py`)
   - **Usage**: Permanent database at `/home/a0112/Infrastructure/db/siph_memory.db`. Stores historical simulation runs and engineering design decisions (`log_sim`, `query_sim`, `log_decision`).
5. **`host-bridge` (WSL2-to-Windows Host Command Bridge)**:
   - **Path**: `/home/a0112/Infrastructure/.agents/skills/host-bridge/SKILL.md` (`host_bridge.py`)
   - **Usage**: Execute Windows host CMD, PowerShell, hardware checks (`wmic`), or native Windows apps (`matlab.exe`, Lumerical) from WSL2 using strict timeout wrappers.
6. **`/grad-simulate` (Automated Experimental Pipeline)**:
   - **Path**: `.agents/skills/grad-simulate/SKILL.md`
   - **Usage**: Type `/grad-simulate '{"RF": 150000, "CD": 5e-12}'` to run parameter sweeps (`matlab-runner`), record results directly into SQLite (`siph-memory`), display a comparative summary table, and send an executive alert to Discord channel `1490488016102232084`.

**Note**: The "Wildfire Warning Node" has been pivoted to the "Smart Leaf" concept based on the V-OSEM PDF.
 Do not request the project PDF again; all requirements are summarized here and in the root `project.pdf`.
