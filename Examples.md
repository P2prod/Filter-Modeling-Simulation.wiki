This page presents scripts written in the different languages of the softwares presented, so that they can be easily compared. 
For Simulink and Xcos, functional diagrams will be presented, as these two software packages are graphical editors that can be used to link elementary functional blocks together.

The filters used in these examples are:
* the lead-lag filter which is a first order filter with a numerator different from 1,
* the 2nd order filter (low and high pass)

# Case of Lead-lag filter
Its transfer function is reminded below:

$\displaystyle \frac{Y(p)}{U(p)}=\frac{1+T_1·p}{1+T_2·p}$

The associated ode is the following one:
$\displaystyle y(t) + \tau_2 \cdot {dy(t) \over dt} + 1 = u(t) + \tau_1 \cdot {du(t) \over dt}$

* [EXCEL](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/EXCEL)
* [MATHCAD](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/MATHCAD)
* [SCILAB](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/SCILAB)
* [XCOS](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/XCOS)
* [MATLAB](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/MATLAB)
* [SIMULINK](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/SIMULINK)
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

U is the input: a unit step also called heaviside in this example.

Y is the output.

Sometimes, we can found the following expression:
$\displaystyle \frac{p^2}{p^2+2\cdot z\cdot ω\cdot s+ω^2}$
because : $\tau = \frac{1}{\omega}$  where $\omega$ is natural pulsation.

The corresponding ode (ordinary differential equation) is the following one:

$\displaystyle 𝛵^{2}·\frac{d^{2}y(t)}{dt^{2}}+2·z·𝛵·\frac{dy(t)}{dt}+y(t)=T^{2} \cdotp \cfrac{d^{2}u( t)}{dt^{2}}$

As we can see, there is a difficulty that does not exist with the second-order low-pass filter: the term on the right is the second derivative of the filter input. As this input is a unit step (heavisise function), it is discontinuous and this will cause problems in the calculations. Fortunately, there are ways of getting round them, more or less elegantly. 

To be more precise, the second derivative of a Heaviside function (i.e. a unit step) is the first derivative of a Dirac(t) function:

$\displaystyle \frac{d^2Heaviside(t)}{dt^2} = \frac{dDirac(t)}{dt}$

For example, some symbolic solvers ‘understand’ what a step is and are capable of handling Dirac functions and their derivatives. If you're working with more basic software, you have to get round this and use an approximate function of the right-hand member. Numerical results are obtained with an accuracy of the order of 1E-5. These approximations use mathematical functions that are continuous and derivable at all points but which behave like u"(t), i.e. Dirac’(t).

**Example of approximation function:**

The Lorentz-Cauchy function is a good candidate:

$f_lc(t) = \frac{\epsilon}{t^2+{\epsilon}^2}$

with $\epsilon = 100$, we obtain a maximum error of 5E-5. The curve below is the difference between the theoretical function and the approximate function.

![image](https://github.com/user-attachments/assets/4fff9c61-ff89-4431-ab97-1ef9f6bf24b8)

In concrete terms, we apply this function to u(t) in the following ode:

$𝛵^{2}·\frac{d^{2}y(t)}{dt^{2}}+2·z·𝛵·\frac{dy(t)}{dt}+y(t)=T^{2} \cdotp \cfrac{d^{2}u( t)}{dt^{2}}$

$𝛵^{2}·\frac{d^{2}y(t)}{dt^{2}}+2·z·𝛵·\frac{dy(t)}{dt}+y(t)=T^{2} \cdotp \cfrac{d^{2}flc( t)}{dt^{2}}$

$𝛵^{2}·\frac{d^{2}y(t)}{dt^{2}}+2·z·𝛵·\frac{dy(t)}{dt}+y(t)=T^{2} \cdotp \cfrac{d^{2}\frac{\epsilon}{t^2+{\epsilon}^2}}{dt^{2}}$

$𝛵^{2}·\frac{d^{2}y(t)}{dt^{2}}+2·z·𝛵·\frac{dy(t)}{dt}+y(t)=-T^{2} \cdotp \cfrac{2 \cdotp \epsilon \cdotp t}{({t^2+{\epsilon}^2})^{2}}$

Then, any code solver is capable of solving the correct result.

Remark: we obtain the same numerical result with the gaussian function $\displaystyle \frac{1}{\epsilon \cdot \sqrt{\pi}} \cdot e^{- \frac{t^2}{\epsilon}}$ with $\epsilon = 100$


## Examples
### Second order low pass filter
[Second order low pass filter](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/2nd-order-low-pass-filter)


### Second order high pass filter
[Second order high pass filter](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/2nd-order-high-pass-filter)



