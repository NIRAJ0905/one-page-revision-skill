# One-Page Revision Sheet: Piezoelectric Energy Harvesting

### 1. Key Definitions & Core Concepts
- **Direct Piezoelectric Effect:** Generation of electric charge across a material under applied **mechanical stress** (used in harvesters/sensors).
- **33-Mode vs. 31-Mode:** In **33-mode**, force is *parallel* to poling (compression stacks); in **31-mode**, force is *perpendicular* (bending cantilevers).
- **PZT vs. PVDF:** **PZT** (ceramic) offers high charge output ($d_{33}$) but is brittle; **PVDF** (polymer) is flexible for wearables/tiles but has lower output.
- **Internal Capacitance ($C_p$):** Dielectric capacitance of the piezo element that limits current delivery at low frequencies.
- **Impedance Matching:** Tuning load resistance $R_L$ to equal the harvester's capacitive reactance $X_C$ for peak power extraction.

### 2. Essential Formulas, Laws & Rules
| Name | Formula / Rule | Variables & Units | When to Use |
| :--- | :--- | :--- | :--- |
| **Generated Charge (33)** | $Q = d_{33} F$ | $Q$ ($	ext{C}$), $d_{33}$ ($	ext{C/N}$), $F$ ($	ext{N}$) | Direct compressive force on piezo stack |
| **Open-Circuit Voltage** | $V_{\text{oc}} = \frac{Q}{C_p} = g_{33} \sigma t$ | $g_{33}$ ($	ext{Vm/N}$), $\sigma$ ($	ext{Pa}$), $t$ ($	ext{m}$) | Unloaded peak voltage under stress $\sigma$ |
| **Optimal Load** | $R_{\text{opt}} = \frac{1}{2\pi f C_p}$ | $R_{\text{opt}}$ ($\Omega$), $f$ ($	ext{Hz}$), $C_p$ ($	ext{F}$) | Maximizing AC power transfer at freq $f$ |
| **Capacitive Energy** | $E = \frac{1}{2} C_{\text{store}} V^2$ | $E$ ($	ext{J}$), $V$ ($	ext{V}$) | Energy stored in DC buffer capacitor |

### 3. Core Mechanisms: Footstep-to-DC Harvesting Pipeline
1. **Mechanical Excitation:** Footstep applies impulse force $F(t)$ $\rightarrow$ induces mechanical strain/stress in piezo transducer.
2. **Charge Separation:** Crystal dipole alignment shifts $\rightarrow$ produces alternating current $I_p(t)$ across electrodes.
3. **AC-to-DC Rectification:** Full-bridge diode rectifier (or SSHI) converts bipolar AC pulses into unidirectional DC current.
4. **Energy Buffering:** Rectified charge accumulates in storage capacitor $C_{\text{store}}$ until voltage reaches regulator threshold.

### 4. Common Exam Traps & Misconceptions
- **Trap:** Connecting a DC microcontroller directly across piezo terminals. $\rightarrow$ **Fix:** Piezo output is **high-voltage AC**; always rectify and buffer first.
- **Trap:** Assuming static pressure produces continuous DC power. $\rightarrow$ **Fix:** Charge leaks away through $R_p$; continuous power requires **dynamic/changing** stress ($dF/dt \neq 0$).
- **Trap:** Ignoring diode forward voltage drop ($V_d \approx 0.7\,\text{V}$ per diode). $\rightarrow$ **Fix:** A full bridge drops $2V_d \approx 1.4\,\text{V}$; use Schottky diodes or active rectifiers for low-voltage signals.

### 5. Rapid Self-Check
1. Which coupling mode ($33$ or $31$) is used when a footstep compresses a vertical piezoelectric stack?
2. If excitation frequency $f$ doubles, what happens to the optimal load resistance $R_{\text{opt}}$?
3. Why does a piezoelectric tile produce zero steady-state current when someone stands completely still on it?
4. A capacitor of $100\,\mu\text{F}$ is charged to $5\,\text{V}$ by footsteps. How much energy is stored?

**Answer Key:** **1.** $33$-mode | **2.** It halves ($R_{\text{opt}} \propto 1/f$) | **3.** Charge is only generated during changing stress ($dF/dt \neq 0$); static charge dissipates | **4.** $1.25\,\text{mJ}$ ($0.5 \times 10^{-4} \times 25$).
