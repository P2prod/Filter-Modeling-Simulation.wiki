Python is a good tool for simulating filters and performing mathematical calculations. It has specialised packages that offer a syntax similar to that of MATLAB, with very close instructions and identical rendering of curves. The advantage is that it is free.

These packages are :

- control (Python Control Systems), control.matlab, slycot or scipy for calculations (non-exhaustive list),

- seaborn for scientific displays.

You will also need to load packages such as numpy and matplot.lib.

The examples below, relating to the calculation and display of the index response of advance-delay filters, illustrate all this.
# 1st example with seaborn and control.matlab
```python
#-------------------------------------------------------------------------------
# Name:        Lead Lag Filter Step Response with seaborn and control.matlab
# Created:     07/11/2024
#-------------------------------------------------------------------------------
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
import control.matlab as control

T1 = 10 # lead time constant
T2 = 5  # lag time constant

H = control.tf([T1,1],[T2, 1]) # transfer function creation
print(H) # show the transfer fucntion equation

y,t = control.step(H) # creation of the system (values are stored in y,t)
# Syntax is remarkably simple
# It is also possible to get the impulse response by replacing step by impulse

print(t,y) # allow to get the values for each computed point

# plot of the step response
plt.plot(t,y)
plt.xlabel('Time')
plt.title('Step Response')
plt.show()
```
