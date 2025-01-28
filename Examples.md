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

## 3rd example with the recurrence equations
```scilab
// Lead-lag filter - recurrence equation
// Warning : all suites begin from n = 1 in SCILAB and MATLAB
clear x;
clear y;
clf();

N = 4000 ;// Number of points
x = ones(N,1);// X matrice init
y = zeros(N,1);// Y matrix init

Te = 0.01;//Sampling period
T1 = 10;//lead time constant
T2 = 5;//Lag time constant

// Serie init
x(1) = 1;
y(1) = T1/T2;

// Filter coefficients
a = 1 - (Te/T2);
b = T1/T2;
c = (Te - T1)/T2;

// Recurrence equation (starting at n = 2 because of init constraints) 
for n = 2:N
    y(n) = a*y(n-1) + b*x(n) + c*x(n-1);
end

// Plot
figure("position",[200;200;800;600]);
plot(y, '.-')
xgrid();
```

## 4th example with state space approach
```scilab
// Lead lag filter Scilab State Space Modeling with syslin
 
// Reminder : state space model is build with the follwing matrix system
// X' = AX + BU
// Y  = CX + DU
// X are state variables, Y are the outputs
// A, B, C, D are the matrices of the state-space system representation

// Parameters
T1 = 10;
T2 = 5;

// State space matrices
A=-1/T2;
B = 1/T2;
C = (1-T1/T2);
D = T1/T2;

// Initial state 
X0 = 0;  

// Building the system from the matrices
LL_sys = syslin('c', A, B, C, D, X0); // 'c' means a continuous time system

// Simulation of time response of the system 
//The response of the system is stored in ys through 'csim' instruction. 
t=0:0.01:40;//time domain for which we are going to perform the simulation
ys=csim("step",t,LL_sys);// unit step input (the step value is assigned at t = 0 s)

//To plot its variation in time, we’ll use the following Scilab instructions:
plot(t,ys); 
xgrid();
xlabel('t')
title 'Lead Lag filter step response for T1=10s and T2=5s'

// Recover the transfer function (optional)
h = clean(ss2tf(LL_sys));// this instruction returns the transfer function

```