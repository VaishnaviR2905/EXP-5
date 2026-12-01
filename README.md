# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | R VAISHNAVI | **Reg. No.:** | 26019110 |
|---|---|---|---|
| **Date:** |01.12.2026 | **Batch / Section:** | |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation
*[ Insert the line regulation circuit diagram here ]*
<img width="1280" height="666" alt="image" src="https://github.com/user-attachments/assets/a3abc57f-9361-4451-9cdc-a8d66c38303c" />

**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation
*[ Insert the load regulation circuit diagram here ]*
<img width="1280" height="602" alt="image" src="https://github.com/user-attachments/assets/8126549e-07ac-4ba6-bcf7-6813363af465" />

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation
*[ Paste the Proteus line regulation simulation screenshot here ]*
<img width="976" height="612" alt="Screenshot 2026-11-29 193128" src="https://github.com/user-attachments/assets/44fba9a9-3c80-4289-8dda-bb22e37db737" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation
*[ Paste the Proteus load regulation simulation screenshot here ]*
<img width="977" height="612" alt="Screenshot 2026-11-29 193200" src="https://github.com/user-attachments/assets/9502a7e2-9cd6-4fab-b6b3-28eb5531e903" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation

|<img width="1280" height="970" alt="image" src="https://github.com/user-attachments/assets/3dba7a59-a93c-4231-b8ff-db8b144c4e70" />
 
### B. Load regulation 

<img width="1280" height="814" alt="image" src="https://github.com/user-attachments/assets/9cf07748-68d2-49ac-8ef0-60a73b84d4a0" />

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)
*[ Paste / draw the line regulation graph here ]*
<img width="1280" height="1097" alt="image" src="https://github.com/user-attachments/assets/e0f4d76e-4df5-4734-8d0b-ed7773f5ea9f" />

**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)
*[ Paste / draw the load regulation graph here ]*
<img width="1280" height="1021" alt="image" src="https://github.com/user-attachments/assets/5601fe40-0fca-44e7-93a6-69b61486a5b7" />

**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
