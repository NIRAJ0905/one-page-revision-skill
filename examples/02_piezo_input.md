# Notes: Piezoelectric Energy Harvesting Fundamentals
Piezoelectric materials generate electric charge when subjected to mechanical stress (direct piezoelectric effect) and deform when an electric field is applied (converse effect). Common materials: PZT (Lead Zirconate Titanate - high coupling, brittle) and PVDF (polymer - flexible, lower d33).
- Coupling Modes:
  - 33-mode: Force applied parallel to poling axis (e.g., stacked piezos under footsteps). Charge Q = d33 * F.
  - 31-mode: Force applied perpendicular to poling axis (e.g., cantilever beam bending). Charge Q = d31 * F * (L/t).
- Open-circuit voltage: V_oc = (d * F * t) / (eps_0 * eps_r * A) = g * sigma * t, where g = d / (eps_0 * eps_r) is the piezoelectric voltage constant.
- Electrical Equivalent Model: Current source I_p in parallel with internal plate capacitance C_p and leakage resistance R_p.
- Maximum Power Transfer: Achieved when load resistance matches internal capacitive reactance at excitation frequency f: R_opt = 1 / (2 * pi * f * C_p).
- Power Conditioning: Piezo output is high-voltage, low-current AC. Requires a full-bridge rectifier (or SSHI circuit) + storage capacitor to power DC sensors.
