# Lab 5 – Switch and Control: Transistors  

**Group Members:** Bailey DiOrio, Eva Collins  
**Date Submitted:** March 1st, 2026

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

# Part 1 – LED Driving Circuits  

---
## Procedure – Part 1: LED Driving Circuits

### Circuit 1 – LED Directly Connected to Switch

1. Measured the actual resistance values of the 270Ω, 1kΩ, and 2.2Ω resistors using a digital multimeter and recorded them in Table 1.
2. Built the circuit shown in Figure 3:
   - Connected the 5V supply to one terminal of the sliding switch.
   - Connected the other terminal of the switch to resistor R1 (268.9Ω).
   - Connected R1 in series with the LED.
   - Connected the cathode of the LED to ground.
3. Verified all polarities before applying power.
4. With the switch ON and OFF, measured voltages at:
   - T1 (5V supply)
   - T2 (node between resistor and LED)
   - T3 (ground side of LED)
5. Measured all voltages with respect to ground (T4).
6. Calculated the voltage across R1 using:
   
   VR1 = T1 − T2

7. Used Ohm’s Law to calculate LED current:

   I = VR1 / R1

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
4. Measured voltages at:
   - T2 (LED node)
   - T3 (Collector–Emitter voltage, VCE)
   - T5 (Base–Emitter voltage, VBE)
   - T6 (base input voltage)
5. Calculated:
   - Collector current (IC) using R1
   - Base current (IB) using R2
   - Gain using IC / IB

This circuit allowed us to compare LED current when driven through a transistor versus directly from a switch.
## Table 1 – Measured Resistor Values

| Resistor (Nominal) | Actual Value (Ω) |
|--------------------|------------------|
| 270Ω               | 268.9Ω           |
| 1kΩ                | 985Ω             |
| 2.2Ω               | 2.4Ω             |

---

## Circuit 1 – LED Directly Connected to Switch  

### Table 2 – Measured Voltages

| Test Point | Switch ON (V) | Switch OFF (V) |
|------------|---------------|----------------|
| T2         | 2.720         | 4.999          |
| T3         | 0.000         | 2.794          |
| T1         | 5.000         | 5.000          |

---

### Voltage Across Components (Switch ON)

Voltage across R1:

```
VR1 = T1 - T2  
VR1 = 5.000 - 2.720  
VR1 = 2.280 V
```

Current through LED (using R1 only):

```
I = VR1 / R  
I = 2.280 / 268.9  
I = 0.00848 A  
I ≈ 8.48 mA
```

When the switch is OFF, current ≈ 0 A.

---

## Circuit 2 – LED Driven by Transistor (Figure 4)

### Table 3 – Measured Voltages

| Test Point | Switch ON (V) | Switch OFF (V) |
|------------|---------------|----------------|
| T2         | 2.728         | 4.979          |
| T3 (VCE)   | 0.011         | 2.790          |
| T5 (VBE)   | 0.686         | 0.002          |
| T6         | 4.985         | 0.002          |

---

### Current Calculations (Switch ON)

Voltage across R1:

```
VR1 = 5.000 - 2.728  
VR1 = 2.272 V
```

Collector Current (IC):

```
IC = 2.272 / 268.9  
IC = 0.00845 A  
IC ≈ 8.45 mA
```

Voltage across R2 (base resistor):

```
VR2 = 4.985 - 0.686  
VR2 = 4.299 V
```

Base Current (IB):

```
IB = 4.299 / 985  
IB = 0.00436 A  
IB ≈ 4.36 mA
```

---

# Part 1 – LED Control with Potentiometer (Figure 5)

---

### Table 4 – Measured Values

| Test Point | Dim | Mid 1 | Mid 2 | Bright |
|------------|------|--------|--------|--------|
| T2         | 4.970 | 4.662 | 3.530 | 2.756 |
| T3 (VCE)   | 2.592 | 2.135 | 0.877 | 0.043 |
| T5 (VBE)   | 0.462 | 0.559 | 0.598 | 0.621 |
| T6         | 0.462 | 0.572 | 0.651 | 1.011 |

---

## Graphs – LED Control Using Transistor

### 1. Base Current (IB) vs. VT6

*(Insert Graph 1 Here)*

![IB vs VT6](insert_graph_here.png)

---

### 2. Collector Current (IC) vs. VT6

*(Insert Graph 2 Here)*

![IC vs VT6](insert_graph_here.png)

---

### 3. Gain (IC / IB) vs. VT6

*(Insert Graph 3 Here)*

![Gain vs VT6](insert_graph_here.png)

---

### 4. VCE vs. VT6

*(Insert Graph 4 Here)*

![VCE vs VT6](insert_graph_here.png)

---
### Collector Current (IC)

Using R1 = 268.9Ω:

Dim:
```
IC = (5 - 4.970)/268.9  
IC = 0.00011 A  
IC ≈ 0.11 mA
```

Bright:
```
IC = (5 - 2.756)/268.9  
IC = 0.00835 A  
IC ≈ 8.35 mA
```

---

### Base Current (IB)

Using R2 = 985Ω:

Dim:
```
IB = (0.462 - 0.462)/985 ≈ 0 A
```

Bright:
```
IB = (1.011 - 0.621)/985  
IB = 0.000396 A  
IB ≈ 0.40 mA
```

---

### Gain (IC / IB)

Bright:
```
Gain ≈ 8.35 mA / 0.40 mA  
Gain ≈ 20.9
```

As base voltage increased, collector current increased, LED brightness increased, VCE decreased, and gain stabilized once saturation was reached.

---

# Part 2 – Motor Driving Circuit

---
## Procedure – Part 2: Motor Driving Circuit

1. Rebuilt the transistor circuit, replacing the LED load with the DC motor.
2. Replaced R1 with the 2.4Ω measured resistor as specified.
3. Connected:
   - Motor between 5V supply and collector.
   - Emitter to ground.
   - Base through R2 (985Ω) to the potentiometer output (T6).
4. Connected the 1kΩ potentiometer between 5V and ground.
   - The wiper (middle pin) was connected to T6 (base input).
5. Slowly adjusted the potentiometer while observing:
   - Motor speed
   - Voltage at T2 (motor supply node)
6. Recorded measurements at:
   - Slow motor (just beginning to rotate)
   - Two midpoint values
   - Fast motor (maximum steady speed)
7. For each case, measured:
   - T2
   - T3 (VCE)
   - T5 (VBE)
   - T6 (base input voltage)
8. Calculated:
   - Motor current (IC) using R1
   - Base current (IB) using R2
   - Gain (IC / IB)

This part demonstrated how a small base current controls a much larger motor current, and how transistor saturation affects voltage drop and power delivery to the motor.

### Table 5 – Measured Values

| Test Point | Slow | Mid 1 | Mid 2 | Fast |
|------------|-------|--------|--------|-------|
| T2         | 4.850 | 4.789 | 4.792 | 4.784 |
| T3 (VCE)   | 3.333 | 0.376 | 0.102 | 0.077 |
| T5 (VBE)   | 0.642 | 0.665 | 0.686 | 0.705 |
| T6         | 1.040 | 1.305 | 2.642 | 4.952 |

---

## Graphs – Motor Control Using Transistor

### 1. Base Current (IB) vs. VT6

*(Insert Graph 5 Here)*

![IB vs VT6 - Motor](insert_graph_here.png)

---

### 2. Collector Current (IC) vs. VT6

*(Insert Graph 6 Here)*

![IC vs VT6 - Motor](insert_graph_here.png)

---

### 3. Gain (IC / IB) vs. VT6

*(Insert Graph 7 Here)*

![Gain vs VT6 - Motor](insert_graph_here.png)

---

### 4. VCE vs. VT6

*(Insert Graph 8 Here)*

![VCE vs VT6 - Motor](insert_graph_here.png)

---
### Collector Current (Motor Current)

Fast setting:

```
IC = (5 - 4.784)/2.4  
IC = 0.216/2.4  
IC = 0.09 A  
IC ≈ 90 mA
```
---

# Discussion

## Discussion Question 1  
**How does the current through the LED compare between circuits 1 and 2?**

In Circuit 1 (LED directly connected to the switch), the LED current was approximately:

I ≈ 8.48 mA  

In Circuit 2 (LED driven through the transistor), the LED current was approximately:

I ≈ 8.45 mA  

The currents are nearly identical. This shows that when the transistor is in saturation, it behaves like a closed switch with a very small voltage drop. The transistor did not significantly change the LED current compared to the direct-switch circuit.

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

IC ≈ 90 mA  

The LED circuit current was approximately:

IC ≈ 8.4 mA  

The motor requires significantly more current than the LED (over 10 times more). The switch is rated for up to 200 mA at 30 V, so it could technically support the 90 mA motor current. However, using the transistor is preferred because:

- It protects the switch from high current  
- It allows current control using the potentiometer  
- It allows a small base current to control a much larger collector current  

---

## What We Learned From the Results

From this lab, we learned how a BJT transistor can operate both as a switch and as a current control device. When the transistor is saturated, it behaves like a closed switch with a very small VCE. When the base current is adjusted using the potentiometer, the collector current changes accordingly, which controls LED brightness or motor speed.

We also observed that a small base current can control a much larger collector current. This demonstrates current amplification and explains why transistors are used in switching and motor control applications.

---

# Conclusion

This lab demonstrated how BJTs operate as switches and as current control devices. We learned how to calculate base current, collector current, gain, and voltage drops using measured values.

The most important result was observing how a small base current can control a much larger collector current. This is why transistors are useful in switching and motor control applications. The experiment reinforced how theoretical calculations and real measured values compare in practical circuits.