# One-Page Revision Sheet: Laws of Thermodynamics & Carnot Engine

### 1. Key Definitions & Core Concepts
- **Thermal Equilibrium (Zeroth Law):** Condition where two systems in contact exchange no net heat, establishing **temperature** as a state variable.
- **Internal Energy ($U$):** Total microscopic kinetic and potential energy of a system; depends only on state (for an ideal gas, only on $T$).
- **Adiabatic Process:** Process with **zero heat transfer** ($Q = 0$); system temperature changes solely due to work ($\Delta U = -W$).
- **Isothermal Process:** Process at **constant temperature** ($\Delta T = 0$); for an ideal gas, $\Delta U = 0$ so $Q = W$.
- **Entropy ($S$):** Measure of microscopic disorder/energy dispersal; for any isolated system, $\Delta S \ge 0$ (Second Law).
- **Carnot Engine:** Theoretical **reversible** heat engine operating between $T_H$ and $T_C$ that sets the upper bound on thermal efficiency.

### 2. Essential Formulas, Laws & Rules
| Name | Formula / Rule | Variables & Units | When to Use |
| :--- | :--- | :--- | :--- |
| **First Law** | $\Delta U = Q - W$ | $\Delta U, Q, W$ in Joules ($	ext{J}$) | Any closed thermodynamic process |
| **Entropy Change** | $\Delta S = \int \frac{\delta Q_{\text{rev}}}{T}$ | $S$ ($	ext{J/K}$), $T$ ($	ext{K}$) | Reversible heat transfer at temp $T$ |
| **Thermal Efficiency** | $\eta = \frac{W_{\text{net}}}{Q_H} = 1 - \frac{Q_C}{Q_H}$ | $\eta$ (dimensionless), $Q$ ($	ext{J}$) | Any cyclic heat engine |
| **Carnot Efficiency** | $\eta_{\text{Carnot}} = 1 - \frac{T_C}{T_H}$ | $T_C, T_H$ in **Kelvin ($	ext{K}$)** | Maximum possible efficiency between $T_H, T_C$ |

### 3. Core Mechanisms: The 4-Step Carnot Cycle
1. **Isothermal Expansion ($T_H$):** Gas absorbs heat $Q_H$ from hot reservoir $\rightarrow$ expands slowly $\rightarrow$ does work ($\Delta U = 0$).
2. **Adiabatic Expansion ($Q = 0$):** System insulated $\rightarrow$ gas expands further using internal energy $\rightarrow$ temperature drops $T_H \rightarrow T_C$.
3. **Isothermal Compression ($T_C$):** Surroundings compress gas $\rightarrow$ heat $Q_C$ rejected to cold sink $\rightarrow$ temperature stays $T_C$.
4. **Adiabatic Compression ($Q = 0$):** System insulated $\rightarrow$ compressed back to initial state $\rightarrow$ temperature rises $T_C \rightarrow T_H$.

### 4. Common Exam Traps & Misconceptions
- **Trap:** Plugging Celsius ($^\circ\text{C}$) directly into $\eta_{\text{Carnot}} = 1 - T_C/T_H$. $\rightarrow$ **Fix:** Always convert to **Kelvin** ($T(\text{K}) = T(^\circ\text{C}) + 273.15$).
- **Trap:** Blaming friction alone for why a Carnot engine is $<100\%$ efficient. $\rightarrow$ **Fix:** Even a frictionless ideal engine must reject heat $Q_C$ to complete the cycle unless $T_C = 0\,\text{K}$.
- **Trap:** Sign confusion on work $W$ in the First Law. $\rightarrow$ **Fix:** In $\Delta U = Q - W$, $W > 0$ when gas **expands** (work done *by* system) and $W < 0$ when **compressed**.

### 5. Rapid Self-Check
1. A Carnot engine operates between $327^\circ\text{C}$ and $27^\circ\text{C}$. What is its maximum efficiency?
2. During an adiabatic compression of an ideal gas, does temperature increase, decrease, or stay constant? Why?
3. Why does the Kelvin-Planck statement forbid a 100%-efficient cyclic heat engine even without friction?
4. If an ideal gas expands isothermally and does $500\,\text{J}$ of work, how much heat $Q$ entered the system?

**Answer Key:** **1.** $50\%$ ($1 - 300\text{K}/600\text{K}$) | **2.** Increases ($Q=0, W<0 \Rightarrow \Delta U = -W > 0$) | **3.** Heat must be rejected to a cold sink to return the working fluid to its initial state | **4.** $+500\,\text{J}$ ($\Delta U = 0 \Rightarrow Q = W$).
