This page presents scripts written in the different languages of the software presented, so that they can be easily compared. 
For Simulink and Xcos, functional diagrams will be presented, as these two software packages are graphical editors that can be used to link elementary functional blocks together.

The filters used in these examples are:
* the lead-lag filter which is a first order filter with a numerator different from 1,
* the 2nd order filter (low and high pass)

# Case of Lead-lag filter
Its transfer function is reminded below:

$\displaystyle \frac{Y(p)}{U(p)}=\frac{1+T_1·p}{1+T_2·p}$

The associated ode is the following one:
$\displaystyle \tau_1 \cdot {dy(t) \over dt} + 1 =\tau_2 \cdot {du(t) \over dt} + 1$

* EXCEL
* [MATHCAD](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/MATHCAD)
* [SCILAB](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/SCILAB)
* XCOS
* [MATLAB](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/MATLAB)
* SIMULINK
* [PYTHON](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/PYTHON)
* [MATHEMATICA](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/MATHEMATICA)
* [MAPLE](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/MAPLE)
* [LTSPICE](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/LTSpice)
* [OPENMODELICA](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/OPEN-MODELICA)

# Case of 2nd order filter
Why a page dedicated to the 2nd-order low pass and high pass filters?

Because these filters are rather difficult and I have decided to present them in a slightly more advanced way, illustrating how to model and simulate  them so that they can be used in simulation tools. To this end, I give examples of code in Python, Matlab, Scilab, etc.

## Second order low pass filter
The transfer function of the second order low pass filter is the following one:

$\displaystyle \frac{Y( p)}{U( p)} = \frac{1}{\tau^{2} \cdotp p^{2} +2 \cdotp z \cdotp \tau \cdotp p+1}$

where p is the Laplace operator. The Laplace variable is also called s. Both are used interchangeably in this article.

$\tau$ is the time constant of the filter and z is its damping coefficient.

U is the input: a unit step also called heaviside.

Y is the output.

Sometimes, we can found the following expression:

$\displaystyle \frac{Y( p)}{U( p)} = \frac{ \omega^{2}}{p^{2} +2\cdotp z\cdotp \omega \cdotp p+\omega^{2}}$ because : $\tau = \frac{1}{\omega}$  where $\omega$ is natural pulsation.

The corresponding ode (ordinary differential equation) is the following one:

$\displaystyle 𝛵^{2}·\frac{d^{2}y(t)}{dt^{2}}+2·z·𝛵·\frac{dy(t)}{dt}+y(t)=u(t)$

The input can be set to 1 because t is assumed to be > 0. This greatly simplifies calculations, compared with the high-pass filter.

So, we get the definitive transfer function for a 2nd-order low pass filter:

$\displaystyle 𝛵^{2}·\frac{d^{2}y(t)}{dt^{2}}+2·z·𝛵·\frac{dy(t)}{dt}+y(t)=1$

## Second order high pass filter
The transfer function of the second order high pass filter is the following one:

$\displaystyle \frac{Y( p)}{U( p)} = \frac{\tau ^{2} \cdotp p^{2}}{\tau ^{2} \cdotp p^{2} +2\cdotp z\cdotp \tau \cdotp p+1}$ 

where p is the Laplace operator. The Laplace variable is also called s. Both are used interchangeably in this article.

$\tau$ is the time constant of the filter and z is its damping coefficient.

U is the input: a unit step also called heaviside.

Y is the output.

$\displaystyle \frac{p^2}{p^2+2\cdot z\cdot ω\cdot s+ω^p}$
because : $\tau = \frac{1}{\omega}$  where <math>\omega</math> is natural pulsation.

The corresponding ode (ordinary differential equation) is the following one:

$\displaystyle 𝛵^{2}·\frac{d^{2}y(t)}{dt^{2}}+2·z·𝛵·\frac{dy(t)}{dt}+y(t)=T^{2} \cdotp \cfrac{d^{2}u( t)}{dt^{2}}$

As we can see, there is a difficulty that does not exist with the second-order low-pass filter: the term on the right is the second derivative of the filter input. As this input is a unit step (heavisise function), it is discontinuous and this will cause problems in the calculations. Fortunately, there are ways of getting round them, more or less elegantly. 

To be more precise, the second derivative of a Heaviside function (i.e. a unit step) is the first derivative of a Dirac(t) function:

$\displaystyle \frac{d^2Heaviside(t)}{dt^2} = \frac{dDirac(t)}{dt}$

## Examples
### Second order low pass filter
The principle used to validate the filter is as follows:

![image](https://github.com/user-attachments/assets/5b0460be-ed30-4495-93b6-d20b07498e9d)

There are many ways of solving the problem of the step unit response of the 2nd order high-pass filter, including the following:

- calculation of the theoretical function using the inverse Laplace transform,

- calculating the theoretical function by solving the ode symbolically,

- numerical calculation using Kutta range solvers,

- using specialised software such as Simulink or Xcos,

- use of Excel with recurrence equations

- ...

I'll give a few examples below.

**The theory**

$y(t)= \ - z \cdot e^{-\frac{t z}{T}} \cdot \frac{\sin{\left( \frac{t \sqrt{1 - z^2}}{T} \right)}}{\sqrt{1 - z^2}} + 1 - e^{-\frac{t z}{T}} \cdot \cos{\left( \frac{t \sqrt{1 - z} \cdot \sqrt{z + 1}}{T} \right)}$

Simplification with z = 0.5 and T = 1.5 s :

$\displaystyle y(t) = 1.0 - 0.577 \cdot e^{-0.333 t} \cdot \sin{\left( 0.577 t \right)} - 1.0 \cdot e^{-0.333 t} \cdot \cos{\left( 0.577 t \right)}$

This function was obtained by inverse Laplace transformation. A lot of softwares are capable to do that (Python with SymPy, Matlab, Mathematica for example).

### Second order high pass filter
The principle used to validate the filter is as follows:

![image](https://github.com/user-attachments/assets/16171906-be47-4233-b899-81376436ffd6)

