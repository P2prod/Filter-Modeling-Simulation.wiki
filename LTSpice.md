# Introduction
LTSpice is the Linear Technology customized version of Spice. 
There are a lot of Spice versions such as PSpice or NGSpice.

SPICE (Simulation Program with Integrated Circuit Emphasis) is a widely used software tool for simulating and analyzing electrical circuits. Originally developed at the University of California, Berkeley, in the 1970s, SPICE is now a standard for analog circuit simulation in engineering and academia.

Many modern tools and simulators are based on or derived from SPICE, including:

* LTspice: A popular free SPICE-based tool from Analog Devices.
* PSpice: A commercial version with extended features.
* Ngspice: An open-source version.

Applications:
* Circuit Design: Used by engineers to design and test circuits before building physical prototypes.
* Education: Students use SPICE to learn about circuit behavior and analysis.
* Research and Development: SPICE is a tool for developing new electronic devices and systems.

Key Features of SPICE:
* Circuit Simulation: SPICE can simulate a wide range of circuits, including analog, digital, and mixed-signal circuits.
* Modeling Components: It supports a variety of electronic components such as resistors, capacitors, inductors, diodes, transistors (BJTs, MOSFETs), and more.
* AC Analysis: Frequency response of the circuit.
* DC Analysis: Steady-state behavior of circuits under constant input conditions.
* Transient Analysis: Time-domain simulation to study how circuits respond to time-varying inputs or initial conditions.
* Noise Analysis: Evaluates the noise performance of circuits.
* Parameterized Simulation: Allows parameter sweeps to study circuit performance over a range of values.

# Filter modelling using LTSpice
There are 3 ways to model a filter in LTSpice

1. By drawing the circuit with its components (R, L, C, Opamps, ...)
2. By using Laplace transform with embedded tool
3. By using behavioural source (with this 3rd option, it is also possible to solve ODEs)

# Examples
## Using components
![image](https://github.com/user-attachments/assets/49238471-ab74-4bf8-a903-00b7d849d2ac)


## Using Laplace Transform
![image](https://github.com/user-attachments/assets/9222cc16-ef88-4d4f-beeb-9130f0c2712d)

## Using ODE:   $K1.y"(t) + K2.y'(t) + K3.y(t) = F(t)$
F(t) is the unit step, y(t) is the output, K1, K2 and K3 are the coefficients of the 2nd order low pass filter.
B1, B2 and B3 are behavioural voltage sources.

![image](https://github.com/user-attachments/assets/f38adc81-ea7f-4624-ac9a-acbac93cd77a)


![image](https://github.com/user-attachments/assets/e1a92133-7bc9-40a3-b09e-23e05f2102b6)

