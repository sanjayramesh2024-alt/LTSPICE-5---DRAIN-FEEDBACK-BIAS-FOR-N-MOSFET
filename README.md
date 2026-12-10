# Drain-Feedback Bias for N-Channel MOSFET (LTspice)

This repository contains the LTspice schematic and DC operating point (`.op`) simulation results for a **drain-feedback bias** (self-bias) circuit using an N-channel enhancement MOSFET (**IRFH6200**).

## Repository Contents
* `LT SPICE EXP 4 part 2.asc` — LTspice simulation schematic file.
* `nmosfet drain feedback bias.PNG` — Circuit schematic screenshot.
* `nmosfet drain feedback bias operating point.png` — DC operating point (`.op`) simulation results.

## Circuit Diagram
![N-MOSFET Drain-Feedback Bias Schematic](nmosfet%20drain%20feedback%20bias.PNG)

## Circuit Components
* **MOSFET ($M_1$):** IRFH6200 (N-channel enhancement power MOSFET)
* **Supply Voltage ($V_1$):** $20\text{ V}$ DC
* **Drain Resistor ($R_2$):** $4.7\text{ k}\Omega$
* **Feedback Resistor ($R_1$):** $1\text{ M}\Omega$ ($10^6\ \Omega$)

## Working Principle
1. **Self-Biasing Mechanism:** A MOSFET draws virtually zero DC gate current ($I_G \approx 0$). Consequently, there is no voltage drop across the feedback resistor $R_1$, forcing the gate voltage to equal the drain voltage ($V_G = V_D$).
2. **Saturation Region Operation:** Because the source is connected directly to ground ($V_S = 0\text{ V}$), $V_{GS} = V_{DS}$. Since $V_{DS} > V_{GS} - V_{GS(th)}$ always holds when $V_{GS(th)} > 0$, the MOSFET is guaranteed to operate in the **saturation (active) region**.
3. **Q-Point Stability:** Negative feedback stabilizes the operating point. If the drain current ($I_D$) increases, the voltage drop across $R_2$ increases, lowering $V_D$ and $V_GS$, which counteracts the rise in $I_D$.

## Result
The DC operating point (`.op`) analysis of the N-channel MOSFET drain-feedback bias circuit was successfully simulated in LTspice, and the Q-point values were verified:

* **Drain-to-Source Voltage ($V_{DS}$):** $\approx 0.90\text{ V}$
* **Gate-to-Source Voltage ($V_{GS}$):** $\approx 0.90\text{ V}$
* **Drain Current ($I_D$):** $\approx 4.06\text{ mA}$
* **Operating Region:** Saturation (Active) Region ($V_{DS} = V_{GS} > V_{GS} - V_{GS(th)}$)

![Operating Point Simulation Results](nmosfet%20drain%20feedback%20bias%20operating%20point.png)

## How to Run
1. Download `LT SPICE EXP 4 part 2.asc`.
2. Open the file in **LTspice**.
3. Click **Run** to execute the `.op` analysis and view the node voltages and branch currents.
