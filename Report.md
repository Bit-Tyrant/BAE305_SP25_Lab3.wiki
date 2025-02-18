# Lab 3 -- Transistors as Switches
***

By: Zachary Lloyd, Andrew Meade, Z Uruakpa

***
## Summary
***
In this lab we wanted to test the behavior of transistors in a circuit. We tested the effects of a BJT, or bipolar junction transistor on a circuit operating an LED and an electric motor. A BJT is a simple form of a transistor, that allowed us to observe its effects as both a switch and a current regulator. By using the LED and an electric motor attached to a pair of wheels, we were able to observe directly, by the changing brightness and speed of the wheels spinning, how the transistor effects the current going through these devices. We also explored diodes, which are essential for controlling the direction of current flow as part of our circuit. We used a potentiometer to alter the current flowing into the transistor to explore its different functions, as the transistors behavior is dependent on the amount of current flowing into its base.
  
We tested 3 circuits, one with an LED diode, another including a transistor with the LED, and finally one with a motor and transistor. The tests showed the usefulness of a transistor to amplify current as well as to act as a switch. We also saw the difference between ideal and real transistors, as variable voltage across the transistor makes it less effective as a switch than an ideal one would be, and can cause variable gain in the current. 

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

All circuits were built onto the provided breadboard in the format that was described in the assignment prompt. The 1st circuit was built without a transistor, simply including a switch and an LED

<img src= https://github.com/user-attachments/assets/681d9ce2-c29f-49bb-b487-2d7e584f1795 width=50%>

*Image 1.* Circuit 1 and setting up the connections

***

The 2nd circuit was built with a transistor included to test the gain. A potentiometer was added to adjust the current and voltage at various levels of LED luminosity. The luminosity was not measured, the brightness was observed as relative to the other levels.

<img src= https://github.com/user-attachments/assets/bb36f53e-637c-4a76-a318-f2a5109e7c44 width=50%>

*Image 2.* Inclusion of the Transistor in the circuit

<img src= https://github.com/user-attachments/assets/ea183975-cefa-4606-8a60-c7723a5fb316 width=50%>

*Image 3.* The circuit including a potentiometer

***

The 3rd Circuit included a motor to observe the voltage and current at different speeds, similarly to how the potentiometer was used in the 2nd test.

***
## Test Equipment
***

1.) Fluke 87 V DMM

2.) Power Supply

***
## Test Procedure and Results
***
A total of four circuits were built with the given schematics. We ensured to measure every resistor used and measured the voltages at each test point with respect to ground as labeled on each schematic diagram. 


### Circuit 1
For circuit 1 which included LEDs, we measured voltage drops across the transistor, the given test points, and the components: Resistor 1 (R1) and LED 1 in respect to ground when the LED was switched off and switched on, as well as measured the current through LED1 when the LED was switched on and off. 
Values were recorded in a table


### Circuit 2
For circuit 2 which included LEDs and two resistors, we measured voltage drops across the transistor, the given test points, and the components: Resistor 1 and 2 (R1 and R2), LED 1, and S1 in respect to ground when the LED was switched off and switched on, as well as measured the current through LED1 and Resistor 2 when the LED was switched on and off. Values were recorded in a table

### Circuit 3
For Circuit 3 which included a potentiometer, we measured the voltage across the given test points, and the components: Resistor 1 and 2 (R1 and R2) and LED 1 with respect to ground when: The LED was dim, A midpoint 1, a midpoint 2 and when the LED was bright by adjusting the potentiometer for each scenario.
We further measured the current through LED1 (Collector current) and R2 (base current) for each scenario and used their values to determine the Gain for each scenario using the formular: Gain = Collector Current/ Base current 
Every value measured was double checked and recorded in a table 

### Circuit 4
For circuit 4 that included a motor, we measured the voltage across the given test points, and components: Resistor 1 and 2 (R1 and R2) and Motor 1 (M1) in respect to ground when: The motor was on a low setting, A midpoint 1, a midpoint 2 and when the motor was on a fast setting by adjusting the potentiometer for each scenario. 
We further measured the current through M1 (Collector current) and R2 (base current) for each scenario and used their values to determine the Gain for each scenario using the formular: Gain = Collector Current/ Base current 
Every value measured was double checked and recorded in a table 



<img src= https://github.com/user-attachments/assets/c5a4d349-f0b1-4f2c-8405-c423739dca5a width=50%>

*Image 4.* Testing the function of the LED circuit

<img src= https://github.com/user-attachments/assets/2fadbcbb-7944-4168-ad7f-2b45f9fb2ba7 width=50%>

*Image 5.* Z Uruakpa adjusting the brightness of the LED using the potentiometer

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

Between Circuit 1 and Circuit 2, the LED receives a different amount of current. When a transistor is added into circuit 2, the current through the LED increases from ≈10 mA in Circuit 1, to ≈15 mA in Circuit 2.

***

The measured V<sub>CE</sub> is 3.695 V when the switch is off, significantly more than 1.2 V, and is 15 mV when the switch is on. Simply comparing between the V<sub>CE</sub> of the datasheet (1.2 V) and that of the measured V<sub>CE</sub>, the transistor isn't operating in the saturation region. 

***

V<sub>CE</sub> across Q<sub>1</sub> while the motor is on the fast setting is 70 mV( Table 5), while V<sub>CE</sub>  for the brightest setting on the LED is 15 mV(Table 4) . Both of these are non-zero, and different from each other, showing that a non-ideal transistor can never act as a perfect switch even when it is all the way on. There is always a small variable voltage drop across the transistor. This can also contribute to some variation in gain. 

***

Current through the motor on the fast setting: 79.4mA

Current through the LED on the first circuit: 10.95mA

Comparing these 2 values, it's apparent that the transistor is necessary to create the current gain the motor requires to run at that speed.

***
## Conclusion
***
Through this lab, we developed a stronger grasp of diodes and BJTs, particularly their practical applications and limitations. A key takeaway was the distinction between ideal and real transistors. While ideal transistors are often treated as perfect switches, the lab revealed that in reality, a small voltage drop always exists between the collector and emitter. We also learned about how their gain (β) depends on load conditions, and how they could be used to amplify current to apply t devices that require a higher current than might be practical to apply otherwise. Understanding these factors is essential for designing reliable circuits. Additionally, the lab highlighted the role of diodes, including LEDs, in modern electronics, and helped us learn how to use potentiometers, transistors and diodes together to make more complex circuits that can have variable outputs. By experimenting with BJTs in different configurations, we learned how to use them effectively for both switching and current control. This hands-on experience helped show the relationship between theory and real-world applications, deepening our understanding of semiconductor devices in practical circuits. 






