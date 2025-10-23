# Full Adder Design using GPDK45 Technology

## 📘 Project Overview
This project implements a **1-bit Full Adder** circuit using the **Cadence Virtuoso** design environment and **GPDK45 (45nm Generic Process Design Kit)** technology.  
The design includes both the **schematic** and **layout** of the circuit, along with simulation results for functional verification.

---

## 🧩 Design Details

### 🔹 Technology
- **Technology Node:** 45nm (GPDK45)
- **Tool Used:** Cadence Virtuoso
- **Simulation Tool:** Spectre / ADE L
- **Process Design Kit (PDK):** gpdk45

### 🔹 Circuit Description
A full adder performs the arithmetic sum of three input bits: **A**, **B**, and **Cin (Carry-in)**.  
It produces two outputs:
- **Sum**
- **Cout (Carry-out)**

The boolean equations are:
Sum = A ⊕ B ⊕ Cin
Cout = (A · B) + (Cin · (A ⊕ B))


---

## 🧠 Design Flow

1. **Schematic Design:**
   - Created the full adder schematic using boolean expression in CMOS circuitry .
   - Verified the circuit using **Electrical Rule Check (ERC)** and **Design Rule Check (DRC)**.

2. **Simulation:**
   - Performed transient analysis in **Cadence ADE**.
   - Verified truth table correctness for all 8 input combinations.

3. **Layout Design:**
   - Designed layout in **Virtuoso Layout Editor**.
   - Ensured **Design Rule Check (DRC)** and **Layout Versus Schematic (LVS)** were clean.

4. **Verification:**
   - Performed **DRC**, **LVS**, and **Parasitic Extraction (PEX)**.
   - Confirmed post-layout simulation matched schematic results.

---

## 📊 Results

| A | B | Cin | Sum | Cout |
|:-:|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |



---

## ⚙️ Tools and Environment
- **Cadence Virtuoso IC617 / ICADVM20.1**
- **GPDK45 PDK**
- **Spectre Simulator**
- **Linux (RHEL / Ubuntu)**
