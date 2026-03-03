# Lab 5 – Switch and Control: Transistors  

**Group Members:** Bailey DiOrio, Eva Collins  
**Date Submitted:** March 2nd, 2026

---

# Introduction

The purpose of this lab was to learn how diodes and bipolar junction transistors (BJTs) operate in practical circuits. In this lab, the TIP31C transistor was used as a switch and as a current control device. 

We compared circuits where an LED was driven directly by a switch versus through a transistor. We then used a potentiometer to vary base current and observe how collector current, gain, and voltage drop across the transistor changed. Finally, the transistor was used to control a DC motor to observe current amplification in a higher-power application.

---

# Methods

## Equipment and Components

- Digital Multimeter  
- DC Power Supply (5V)  
- Resistors: 270Ω, 1kΩ, 2.2Ω  
- LED  
- Sliding switch  
- Electric motor  
- NTE125 diode  
- 1kΩ potentiometer  
- TIP31C transistor  

---

## Part 1 – LED Driving Circuits  

### Circuit 1 – LED Directly Connected to Switch

1. Measured the actual resistance values of the 270Ω, 1kΩ, and 2.2Ω resistors using a digital multimeter and recorded them in Table 1.
2. Built the circuit shown in Figure 3:
   - Connected R1 (268.9Ω) in series with an LED and switch
3. Verified all polarities before applying power.
4. With the switch ON and OFF, measured voltages (with respect to ground) at:
   - T1 (between 5V and R1)
   - T2 (between resistor and LED)
   - T3 (between LED and Switch)
5. Calculated the voltage across components using: 
   - VR1 = T1 − T2 
   - VLED = T2 - T3 
   - VS1 = T3 - T4
6. Used Ohm’s Law to calculate the current through the LED:
   - I = VR1 / R1

This allowed us to determine the current through the LED without using the LED voltage drop directly.

---

### Circuit 2 – LED Driven by Transistor (Fixed Base Current)

1. Built the circuit shown in Figure 4 using the TIP31C transistor:
   - Connected collector to the LED and resistor (same LED series path as Circuit 1).
   - Connected emitter to ground.
   - Connected base through a 1kΩ resistor (R2 = 985Ω measured) to the switch.
   - Connected the switch to 5V.
2. Verified transistor pinout (Emitter, Base, Collector) before wiring.
3. Applied 5V power.
4. Measured voltages (with respect to ground) at:
   - T2 (between R1 and LED)
   - T3 (Collector–Emitter voltage, VCE)
   - T5 (Base–Emitter voltage, VBE)
   - T6 (base input voltage)
5. Calculated Voltage across (using same method as circuit 1)
5. Calculated (Ohm's Law as well):
   - Collector current (IC) using R1
   - Base current (IB) using R2

This circuit allowed us to compare LED current when driven through a transistor versus directly from a switch.

---

### Circuit 3 - Controlling an LED using a transistor

1. Built same circuit as used in Circuit 2
   - Switched out switch with 1kΩ potentiometer
2. Measured voltages (with respect to ground) at:
   - T2 (between R1 and LED)
   - T3 (Collector–Emitter voltage, VCE)
   - T5 (Base–Emitter voltage, VBE)
   - T6 (base input voltage)
3. Calculated voltages through components (same method as circuits 1&2)
4. Calculated (Ohm's Law):
   - Collector current (IC) using R1
   - Base current (IB) using R2
   - Gain using IC / IB
---

## Part 2 – Motor Driving Circuit

1. Rebuilt the circuit 3, replacing the LED load with the motor.
2. Replaced R1 with the 2.4Ω measured resistor as specified.
3. Slowly adjusted the potentiometer while observing:
   - Motor speed
   - Voltage at T2
4. Recorded measurements at:
   - Slow motor (just beginning to rotate)
   - Two midpoint values
   - Fast motor (maximum steady speed)
5. For each case, measured:
   - T2
   - T3 (VCE)
   - T5 (VBE)
   - T6 (base input voltage)
6. Calculated voltage across components (using same method from Part 1)
7. Calculated (Ohm's Law):
   - Motor current (IC) using R1
   - Base current (IB) using R2
   - Gain (IC / IB)

This part demonstrated how a small base current controls a much larger motor current, and how transistor saturation affects voltage drop and power delivery to the motor.

---

# Results
---
### Table 1 – Measured Resistor Values

| Resistor (Nominal) | Actual Value (Ω) |
|--------------------|------------------|
| 270Ω               | 268.9Ω           |
| 1kΩ                | 985Ω             |
| 2.2Ω               | 2.4Ω             |
---

## Part 1 - Circuit 1 (LED Directly Connected to Switch) Results

<img width="250" height="400" alt="Screenshot 2026-03-02 211831" src="https://github.com/user-attachments/assets/b8ba7bef-9c9f-4fed-9f03-2ad7a72e5df3" />

<img width="300" height="300" alt="Circuit 1" src="https://github.com/user-attachments/assets/8b27c933-0798-47e3-8e10-14cbb500539c" />


_Figure 1 & 2: Circuit 1 Schematic and Constructed Circuit_

### Table 2 – Measured and Calculated* Voltages/Current
_*Calculated using equations in methods section_

| Test Point | Switch ON (V) | Switch OFF (V) |
|------------|---------------|----------------|
| T2         | 2.721         | 4.992          |
| T3         | 0.000         | 2.794          |
| T1         | 4.989         | 4.987          |
| **Component**  | **Switch ON (V)** | **Switch OFF (V)** |
| R1         | 2.268         | 0.005          |
| LED1       | 2.721         | 2.198          |
| S1         | 0.000         | 2.794          |
| **Component**  | **Switch ON (mA**)| **Switch OFF (mA)**|
| LED 1      | 8.434         | 0              |

<img width="250" height="250" alt="Lab 6 circuit 1 ex 2" src="https://github.com/user-attachments/assets/c739858e-ba26-4251-912d-18a5e45a7d78" />
<img width="250" height="250" alt="Lab 6 circuit 1 ex 1" src="https://github.com/user-attachments/assets/0c0c0b85-f36d-452d-9a9b-b4699b00524a" />

_Figures 3 & 4: Examples of how we measured voltages_

---

## Part 1 Circuit 2 – LED Driven by Transistor (Figure 4)

<img width="250" height="350" alt="Screenshot 2026-03-02 211841" src="https://github.com/user-attachments/assets/a1dbd2d4-db02-49c9-b584-982154df7b39" />
<img width="250" height="250" alt="Circuit 2" src="https://github.com/user-attachments/assets/fdf0fa5a-c930-4ff7-aa5f-613671f13a84" />


_Figures 5 & 6: Circuit Schematic and Constructed Circuit for Circuit 2_

### Table 3 – Measured and Calculated* Voltages/Currents
_*Calculated using equations in methods section_

| Test Point | Switch ON (V) | Switch OFF (V) |
|------------|---------------|----------------|
| T2         | 2.728         | 4.979          |
| T3 (VCE)   | 0.011         | 2.790          |
| T5 (VBE)   | 0.686         | 0.002          |
| T6         | 4.985         | 0.002          |
| **Component** | **Switch ON (V)** | **Switch OFF (V)** |
| R1         | 2.251         | 0.000          |
| LED1       | 2.717         | 2.189          |
| R2         | 4.299         | 0.000          |
| S1         | 0.000         | 4.983          |
| **Component** | **Switch ON (mA)** | **Switch OFF (mA)** |
| LED1 (Ic)     | 8.371         | 0.000          |
| R2 (Ib)       | 4.299         | 0.000          |

---
## Part 1 Circuit 3 (Controlling an LED using a transistor) Results
<img width="250" height="350" alt="Screenshot 2026-03-02 211848" src="https://github.com/user-attachments/assets/6a151973-ba9a-443e-81bd-6e2ca8310b34" />
<img width="250" height="250" alt="lab 6 cir 3" src="https://github.com/user-attachments/assets/dc3bef76-7fa7-458f-92c9-f1b85db510f3" />


_Figures 7 & 8: Circuit Schematic and Constructed Circuit for Circuit 3_

### Table 4 – Measured/Calculated Values for circuit 3
_*Calculated using equations in methods section_


| Test Point | Dim (V)| Mid 1 (V) | Mid 2 (V) | Bright (V) |
|------------|--------|-----------|-----------|------------|
| T2         | 4.970 | 4.662 | 3.530 | 2.756 |
| T3 (VCE)   | 2.592 | 2.135 | 0.877 | 0.043 |
| T5 (VBE)   | 0.462 | 0.559 | 0.598 | 0.621 |
| T6         | 0.462 | 0.572 | 0.651 | 1.011 |
| **Component** | **Dim (V)** | **Mid 1 (V)** | **Mid 2 (V)** | **Bright (V)** |
| R1         | 0.015 | 0.323 | 1.455 | 2.229 |
| LED1       | 2.378  | 2.527 | 2.660 | 2.713 |
| R2         | 0.000  | 0.013 | 0.053 | 0.390 |
| **Component** | **Dim (mA)** | **Mid 1 (mA)** | **Mid 2 (mA)** | **Bright (mA)** |
| LED1 (Ic)     | 8.843 | 9.398 | 9.892 | 10.089 |
| R2 (Ib)       | 0.000 | 0.013 | 0.053 | 0.390 |
| Gain (Ic/Ib)  | 0.000 | 772.92 | 286.64 | 25.87 |

<img width="250" height="250" alt="Lab 6 cir 3 ex 2" src="https://github.com/user-attachments/assets/1e91eb66-e61c-4292-900d-5364b5b4ca6c" />
<img width="250" height="250" alt="Lab 6 cir 3 ex 1" src="https://github.com/user-attachments/assets/a8da2237-9496-48d7-9251-c7f6906db09d" />


_Figures 9 & 10: Examples of Voltage Measurements for Circuit 3_

---

## Graphs – LED Control Using Transistor

### 1. Base Current (IB) vs. VT6

<img width="400" height="200" alt="Screenshot 2026-03-02 220506" src="https://github.com/user-attachments/assets/3f9d7aff-b980-42bd-9358-f69b6d1f5a55" />

_Figure 11: Base Current (IB) vs. VT6_

---

### 2. Collector Current (IC) vs. VT6

<img width="400" height="200" alt="Screenshot 2026-03-02 220457" src="https://github.com/user-attachments/assets/fe17732e-f98e-4b41-a8e2-eeddf46daa9b" />

_Figure 12: Collector Current (IC) vs. VT6_

---

### 3. Gain (IC / IB) vs. VT6

<img width="400" height="200" alt="Screenshot 2026-03-02 220516" src="https://github.com/user-attachments/assets/827b24b3-6c8f-48eb-a079-8330bdcafc79" />

_Figure 13: Gain (IC / IB) vs. VT6_

---

### 4. VCE vs. VT6

<img width="400" height="200" alt="Screenshot 2026-03-02 220522" src="https://github.com/user-attachments/assets/ef774812-84a5-460f-acef-3b8dc52efd77" />

_Figure 14: VCE vs. VT6_

---

## Part 2 (Motor Driving Circuit) Results

<img width="250" height="350" alt="Screenshot 2026-03-02 211856" src="https://github.com/user-attachments/assets/ab6cfc6e-5206-40ac-a835-9207af715521" />
<img width="250" height="250" alt="cir 4" src="https://github.com/user-attachments/assets/00d6d828-8adf-4a34-9598-2468ac9ed7f1" />

_Figures 15 & 16: Circuit Schematic and Constructed Circuit for Part 4_

### Table 5 – Measured/Calculated Values for Part 2

| Test Point | Slow | Mid 1 | Mid 2 | Fast |
|------------|-------|--------|--------|-------|
| T2         | 4.850 | 4.789 | 4.792 | 4.784 |
| T3 (VCE)   | 3.333 | 0.376 | 0.102 | 0.077 |
| T5 (VBE)   | 0.642 | 0.665 | 0.686 | 0.705 |
| T6         | 1.040 | 1.305 | 2.642 | 4.952 |
| **Component** | **Slow (V)** | **Mid 1 (V)** | **Mid 2 (V)** | **Fast (V)** |
| R1         | 0.135  | 0.196 | 0.193 | 0.0145 |
| M1         | 1.517  | 4.413 | 4.690 | 4.707  |
| R2         | 0.368  | 0.640 | 1.956 | 4.247  |
| **Component** | **Slow (mA)** | **Mid 1 (mA)** | **Mid 2 (mA)** | **Fast (mA)** |
| M1 (Ic)       | 0.690 | 2.005 | 2.132 | 2.140 |
| R2 (Ib)       | 1.517 | 4.413 | 4.690 | 4.707 |
| Gain (Ic/Ib)  | 0.455 | 0.454 | 0.445 | 0.455 |

<img width="250" height="250" alt="lab 6 cir 4 ex 1" src="https://github.com/user-attachments/assets/f12e2ad6-fdf5-4da8-8d19-dd49aa50426d" />
<img width="250" height="250" alt="lab 6 cir 4 ex 2" src="https://github.com/user-attachments/assets/5bb59614-f900-4430-884e-3341d885f150" />

_Figures 17 & 18: Examples of Voltage Measurements for Part 2_

---

## Graphs – Motor Control Using Transistor

### 1. Base Current (IB) vs. VT6

<img width="400" height="200" alt="Screenshot 2026-03-02 220531" src="https://github.com/user-attachments/assets/3252a5d9-54b5-4a65-8f01-c30d892def32" />

_Figure 19: Base Current (IB) vs. VT6_

---

### 2. Collector Current (IC) vs. VT6

<img width="400" height="200" alt="Screenshot 2026-03-02 220538" src="https://github.com/user-attachments/assets/ae0a8a7f-0854-4d1c-9809-397315c913cd" />

_Figure 20: Collector Current (IC) vs. VT6_

---

### 3. Gain (IC / IB) vs. VT6

<img width="400" height="200" alt="Screenshot 2026-03-02 220548" src="https://github.com/user-attachments/assets/407e8f30-63f1-4687-8ede-9c3aac0cfa7c" />

_Figure 21: Gain (IC / IB) vs. VT6_

---

### 4. VCE vs. VT6

<img width="400" height="200" alt="Screenshot 2026-03-02 220557" src="https://github.com/user-attachments/assets/3423b25d-94f4-4820-a42a-5d06114c8e31" />

_Figure 22: VCE vs. VT6_

---

# Discussion

## Discussion Question 1  
**How does the current through the LED compare between circuits 1 and 2?**

In Circuit 1 (LED directly connected to the switch), the LED current was approximately:

I ≈ 8.43 mA  

In Circuit 2 (LED driven through the transistor), the LED current was approximately:

I ≈ 8.37 mA  

The current values are very close to each other. This shows that when the transistor is in saturation, it behaves like a closed switch with a very small voltage drop. The transistor did not significantly change the LED current compared to the direct-switch circuit.

---

## Discussion Question 2  
**How does the measured VCE compare to the datasheet value? Are we operating in saturation?**

The measured voltage drop across the transistor when the LED was on was:

VCE ≈ 0.011 V  

The datasheet lists a possible maximum saturation voltage of up to 1.2 V. Our measured value is much smaller than that maximum. Since VCE is very close to zero, the transistor was operating in the saturation region. In saturation, the transistor behaves almost like a short circuit between collector and emitter.

---

## Discussion Question 3  
**What is the voltage drop (VCE) across the transistor when the motor is in the Fast setting? How does this compare to the LED circuit?**

For the motor at the Fast setting:

VCE ≈ 0.077 V  

This value is still small and indicates the transistor is in saturation. It is slightly higher than the LED circuit case (0.011 V), but still very low. The increase is expected because the motor draws much more current than the LED.

---

## Discussion Question 4  
**How much current is going through the motor in the Fast setting? How does this compare to the LED circuit? Could the switch support the motor directly?**

Motor current at the Fast setting was approximately:

IC ≈ 2.14 mA  

The LED circuit current was approximately:

IC ≈ 8.4 mA  

The LED circuit therefore drew significantly more current than the motor circuit in this experiment. Since the switch is rated for up to 200 mA at 30 V, both 2.14 mA and 8.4 mA are far below the maximum current rating. Therefore, the switch could safely support either load directly without exceeding its current limit. Under these measured conditions, the transistor would not be strictly required for current-handling capability.

However, in practical applications, motors often draw much larger currents. In those cases, a transistor would still be required to safely handle higher current and to protect control circuitry. The transistor also allows amplification and controlled switching from low-current signals, which is a major advantage in electronic control systems.

---

## What We Learned From the Results

From this lab, we learned how a BJT transistor can operate both as a switch and as a current control device. When the transistor is saturated, it behaves like a closed switch with a very small VCE. When the base current is adjusted using the potentiometer, the collector current changes accordingly, which controls LED brightness or motor speed.

We also observed that a small base current can control a much larger collector current. This demonstrates current amplification and explains why transistors are used in switching and motor control applications.

---

# Conclusion

This lab demonstrated how BJTs operate as switches and as current control devices. We learned how to calculate base current, collector current, gain, and voltage drops using measured values.

The most important result was observing how a small base current can control a much larger collector current. This is why transistors are useful in switching and motor control applications. The experiment reinforced how theoretical calculations and real measured values compare in practical circuits.