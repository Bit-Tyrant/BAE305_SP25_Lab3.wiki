# Lab 3 -- Transistors as Switches
***

By: Zachary Lloyd, Andrew Meade, Z Uruakpa

***
## Summary
***


***
## Materials
***

• Resistors: 2.2Ω, 270Ω, 1kΩ

• An LED (any type)

• A sliding switch (from the Sparkfun inventor’s kit)

• An electric motor (from the Sparkfun inventor's kit)

• A NTE 125 diode

• A 1kΩ trimmer potentiometer

• A TIP31C transistor


***
## Assembly Procedures
***

<img src= https://github.com/user-attachments/assets/bb36f53e-637c-4a76-a318-f2a5109e7c44 width=50%>
*Image 1.* Inclusion of the Transistor in the circuit

<img src= https://github.com/user-attachments/assets/ea183975-cefa-4606-8a60-c7723a5fb316 width=50%>
*Image 2.* The circuit including a potentiometer

***
## Test Equipment
***

1.) Fluke 87 V DMM
2.) Power Supply

***
## Test Procedure and Results
***


<img src= https://github.com/user-attachments/assets/c5a4d349-f0b1-4f2c-8405-c423739dca5a width=50%>
*Image 3.* Testing the function of the LED circuit

<img src= https://github.com/user-attachments/assets/2fadbcbb-7944-4168-ad7f-2b45f9fb2ba7 width=50%>
*Image 4.* Z Uruakpa adjusting the brightness of the LED using the potentiometer


***
## Results
***

*Table 1.* Real values of the resistors
| **Resistor** | **Nominal (&Omega;)** | **Actual (&Omega;)** |
|-|-|-|
| R<sub>1</sub> | 270 | 268.4 |
| R<sub>2</sub> | 1000 | 982 |
| R<sub>3</sub> | 2.2 | 2.4 |


*Table 2.* Measurements in a Circuit with an LED directly connected to a switch.
| **Test Point** | **Voltage (Switch On)** | **Voltage (Switch Off)** |
|-|-|-|
| T<sub>2</sub> | 5 | 0.035 |
| T<sub>3</sub> | 0 | 0 |
||||  
| **Component** | **Voltage Across (Switch On)** | **Voltage Across (Switch Off)** |
| R<sub>1</sub> | 3.120 | 0 |
| LED<sub>1</sub> | 1.869 | 0.035 |
| S<sub>1</sub> | 0 | 3.68 |
||||
| -- | **Current Through (Switch On) (mA)** | **Current Through (Switch Off) (mA)** |
| LED<sub>1</sub> | 10.95 | 0.015 |


*Table 3.* Measurements on a circuit with an LED Connected Through a Transistor

| **Test Point** | **Voltage (Switch On)** | **Voltage (Switch Off)** |
|-|-|-|
| T<sub>2</sub> | 1.881 | 4.979 |
| T<sub>3</sub> (V<sub>CE</sub>) | 0.015 | 3.695 |
| T<sub>5</sub> (V<sub>BE</sub>) | 0.693 | 0.002 |
| T<sub>6</sub> | 4.975 | 0.001 |
||||||
| **Component** | **Voltage Across (Switch On)** | **Voltage Across (Switch Off)** |
| R<sub>1</sub> | 3.095 | 0 |
| LED<sub>1</sub> | 1.835 | 0.038 |
| R<sub>2</sub> | 4.285 | 0 |
| S<sub>1</sub> | 0 | 4.515 |
||||||
| -- | **Current Through (Switch On) (mA)** | **Current Through (Switch Off) (mA)** |
| LED<sub>1</sub> (I<sub>C</sub>) | 15.63 | 0 |
| R<sub>2</sub> (I<sub>B</sub>) | 4.37 | 0 |


*Table 4.* Controlling LED Current using a Transistor.

| **Test Point** | **Voltage (Dim LED)** | **Voltage (Midpoint 1)** | **Voltage (Midpoint 2)** | **Voltage (Bright LED)** |
|-|-|-|-|-|
| T<sub>2</sub> | 4.817 | 4.562 | 3.477 | 1.887 |
| T<sub>3</sub> (V<sub>CE</sub>) | 4.817 | 2.867 | 1.68 | 0.015 |
| T<sub>5</sub> (V<sub>BE</sub>) | 0.55 | 0.575 | 0.607 | 0.693 |
| T<sub>6</sub> | 0.558 | 0.591 | 0.661 | 4.978 |
||||||
| **Component** | **Voltage Across (Dim LED)** | **Voltage Across (Midpoint 1)** | **Voltage Across (Midpoint 2)** | **Voltage Across (Bright LED)** |
| R<sub>1</sub> | 0.161 | 0.41 | 1.445 | 3.08 |
| LED<sub>1</sub> | 1.64 | 1.696 | 1.785 | 1.864 |
| R<sub>2</sub> | 0.007 | 0.017 | 0.053 | 4.285 |
||||||
|--| **Current Through (Dim LED)** | **Current Through (Midpoint 1)** | **Current Through (Midpoint 2)** | **Current Through (Bright LED)** |
| LED<sub>1</sub> (I<sub>C</sub>) | 5.56mA | 6.5mA | 10.2mA | 20.7mA |
| R<sub>2</sub> (I<sub>B</sub>) | 0.01mA |0.017mA| 0.065mA | 4.37mA |
|Gain (I<sub>C</sub>/I<sub>B</sub>)| 556 | 382 | 157 | 4.37 |


*Table 5.* Controlling Motor Current and Speed using a Transistor.

| **Test Point** | **Voltage (Slow Motor)** | **Voltage (Midpoint 1)** | **Voltage (Midpoint 2)** | **Voltage (Fast Motor)** |
|-|-|-|-|-|
| T<sub>2</sub> | 4.78 | 4.78 | 4.78 | 4.8 |
| T<sub>3</sub> (V<sub>CE</sub>) | 2.37 | 0.13 | 0.2 | 0.07 |
| T<sub>5</sub> (V<sub>BE</sub>) | 0.665 | 0.667 | 0.681 | 0.7 |
| T<sub>6</sub> | 1.265 | 1.94 | 1.48 | 4.98 |
| **Component** | **Voltage Across (Slow Motor)** | **Voltage Across (Midpoint 1)** | **Voltage Across (Midpoint 2)** | **Voltage Across (Fast Motor)** |
| R<sub>1</sub> | 0.182 | 0.184 | 0.17 | 0.172 |
| M<sub>1</sub> | 4.016 | 4.67 | 4.56 | 3.138 |
| R<sub>2</sub> | 0.620 | 1.255 | 0.81 | 4.264 |
|--| Current Through (Slow Motor) | Current Through (Midpoint 1) | Current Through (Midpoint 2) | Current Through (Fast Motor) |
| M<sub>1</sub> (I<sub>C</sub>) | 85.6mA | 84.3mA | 80.5mA | 79.4mA |
| R<sub>2</sub> (I<sub>B</sub>) | 0.63mA | 1.27mA | 3.5mA | 4.34mA |
| Gain (I<sub>C</sub>/ I<sub>B</sub>) | 135.87 | 66.4 | 23.0 | 18.3 |



***
## Discussion
***

Discussion Question 1: How does the current through the LED compare between circuits
1 and 2?

Discussion Question 2: The datasheet mentions a maximum voltage drop (VCE) of 1.2V at
saturation. We would like a much smaller value, such as the fraction of a volt that you
measured in the first circuit across the switch, S1, when it is on. How does your
measured VCE compare to the one listed in the datasheet? Do you think we are
operating this transistor in the saturation region?

Discussion Question 1: What is the voltage drop (VCE) across the transistor (Q1) when
the motor is in the Fast setting? How does this compare with the circuit that drove the
LED?

Discussion Question 2: How much current is going through the motor in the Fast
setting? How does this compare to the current that the LED circuit used? If the switch
was only just barely able to meet the current requirements of the LED, could it support
the motor directly or would the transistor switch be required?

***
## Conclusion
***







