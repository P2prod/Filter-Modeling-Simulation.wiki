SIMULINK is MATLAB's graphical editor.
It is similar in principle to XCOS.

Here are a few examples of schematics that can be simulated.

# Lead-lag filter with step and ramp input

![2024-11-08 18_14_27-Window](https://github.com/user-attachments/assets/7f7ddee9-bc74-409c-a651-74e9295b9615)


![2024-11-08 18_15_26-Window](https://github.com/user-attachments/assets/dd5e2d63-a73d-4028-bbd5-623d5a52145b)
![2024-11-08 18_16_59-Window](https://github.com/user-attachments/assets/58470754-1e75-475b-9097-61d0a29a4e06)

# State Space Modeling approach
Let's take the example of the series RLC circuit defined by its transfer function.

![circuit_RLC_serie_tranfer_func](https://github.com/user-attachments/assets/171fb167-aadc-4d00-ae47-df486b550cb5)

## Example by rewriting the transfer function with an arrangement of functional blocks 
We have already seen how to go from a transfer function to a simulable diagram. There are several ways:
1. [the FT is converted in ODE](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/Differential-equations-(ODE)) and the ODE is depicted with functional blocks such as integrators, summing blocks, gains, etc.)
2. The ODE is redesigned to be “compatible” with the SSM approach. See "Example of a system described with a transfer function" in [SSM approach](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/State-Space-Modeling-(SSM))



 
3. We have also seen how to directly make the link with the [SSM approach](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/State-Space-Modeling-(SSM)) by using the standard SSM block diagram. 

The above transfer function can be represented in the following form (it's not the only one possible):

![SSM_diagram_with_Simulink](https://github.com/user-attachments/assets/32791d00-6998-4567-9adc-5ed60e0d23d1)



![Scope_filtre_passe_bas_ordre_2_Simulink](https://github.com/user-attachments/assets/6e383a23-d330-4243-9b4b-a719028d9b60)

_R = 1 Ω, L= 2 H, C=1 F (note: these values are not realistic; they are chosen for educational purposes only)._

## Example with dedicated State Space Block
![Capture_d'écran_2024-10-31_143941](https://github.com/user-attachments/assets/8c946f49-71b5-45af-93be-ed655c37d6ff)

![Scope_filtre_passe_bas_ordre_2_Simulink](https://github.com/user-attachments/assets/6e383a23-d330-4243-9b4b-a719028d9b60)

Last but not least, the matrix system A B, C, D can always be drawn in the same way, as shown in the figure below:

![Capture_d'écran_2024-10-31_152858](https://github.com/user-attachments/assets/4e3228a4-5d9f-45ca-9d05-f6b29feb1154)
