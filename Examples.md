This page presents scripts written in the different languages of the software presented, so that they can be easily compared. 
For Simulink and Xcos, functional diagrams will be presented, as these two software packages are graphical editors that can be used to link elementary functional blocks together.

The filter used for this comparison is the lead-lag filter wihich is a first order filter with a numerator different from 1.

Its transfer function is reminded below:

$\displaystyle \frac{Y(p)}{U(p)}=\frac{1+T_1·p}{1+T_2·p}$

The associated ode is the following one:
$\displaystyle \tau_1 \cdot {dy(t) \over dt} + 1 =\tau_2 \cdot {du(t) \over dt} + 1$

# SCILAB
SCILAB is free and open source software, very closevery similar to MATLAB. It is used for numerical computation providing a powerful computing environment for engineering and scientific applications.

SCILAB is now developed, updated and maintained by DASSAULT SYTEMS. The version at the time of writing is SCILAB 2025.0. There is a community of users exchanging tips and tricks. SCILAB is also widely used in education because it is free. Like MATLAB, SCILAB has a graphical environment that allows you to create circuits using blocks or components (electrical, electronic, mechanical, thermal) and to simulate them. This environment is called XCOS and is the free counterpart to SIMULINK.

## 1st example with the transfer function
```scilab
// Lead-lag filter defined by its Transfer function 

T1 = 10;//Lead time constant
T2 = 5;// Lag time constant

// We will define the numerator and denominator of the transfer function
num = poly([1 T1],'p','c'); // numerator of transfer function ('p' is Laplace variable)
den = poly([1 T2],'p','c'); // denominator of transfer function ('c' means that the polynome is define by its coeff)

// We will define the transfer function as a continuous system
h = syslin('c',num,den);// here is the transfer function ('c' means continuous system)

// Plot
t = linspace(0,40,400);
step = csim('step',t,h);
pulse = csim('impulse',t,h);
plot(t,step);
figure;
plot(t,pulse);
```
## 2nd example (variant)
```scilab
// Lead-lag filter step response with Transfer function

clear all;
clf();

//Time conatants
T1 = 10;
T2 = 5;

// Create the transfer function
s = poly(0,'s')//define the polynome wit Laplas variable s
h = syslin('c',(T1*s + 1)/(T2*s + 1))// Create the linear system

// Plot the step fonction (and impulse)
t = linspace(0,40,400);
ys = csim('step',t,h);
yp = csim('impulse',t,h);
plot(t,ys);
figure;
plot(t,yp);
```