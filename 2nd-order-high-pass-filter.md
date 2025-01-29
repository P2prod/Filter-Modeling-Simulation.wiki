# Introduction

The principle used to validate the filter is as follows:

![image](https://github.com/user-attachments/assets/16171906-be47-4233-b899-81376436ffd6)

The filter that is the subject of this article is simple in practice, since it can be made using 3 basic electronic components: a resistor, a capacitor and an inductor and a DC power supply.

However, the mathematical theory behind it is quite complex.

In general, this type of filter is validated by applying a unit step to the input and observing the output to check that the results are consistent with the theory. It is also possible to use a unit pulse (impulse response) or even a ramp instead.

This article will only deal with the case of the step response.

_Remark: All the code examples presented in this document can be applied to the low-pass filter by modifying the numerator whic becomes simply 1._

# Several methods to get the step response

There are many ways of solving the problem of the step unit response of the 2nd order high-pass filter, including the following:

- calculation of the theoretical function using the inverse Laplace transform,

- calculating the theoretical function by solving the ode symbolically,

- numerical calculation using Kutta range solvers,

- using specialised software such as Simulink or Xcos,

- use of Excel with recurrence equations

- ...

I'll give a few examples below.

# The theory
When a unit step is applied to the filter input, the output is a function whose general equation is given below. It is rather complicated, but simplifies as soon as we assign numerical values to z and T. We then end up with exponentials, sines and cosines.

**Unit step response characteristic function of a second-order high-pass filter:**

$y(t)=-\frac{ \left(- T \cosh{\left(t \sqrt{-1 + \frac{z^{2}}{T^{2}}} \right)} + z \sinh{\left(t \sqrt{-1 + \frac{z^{2}}{T^{2}}} \right)}\right) e^{- \frac{t z}{T}}}{T \sqrt{-1 + \frac{z^{2}}{T^{2}}}}$



Simplification with z = 0.5 and T = 1.5 s :

$\left(-0.577 \sin(0.577 t) + 1.0 \cos(0.577 t)\right) e^{-0.333 t}$

The curve is the following one:

![image](https://github.com/user-attachments/assets/13abb17b-5680-4012-aa65-cf38f5fe0ad1)

The initial value is 1 and the initial slope is $-2 \cdot \frac{z}{t}$.
These values are used in the following calculations. They are intrinsically linked to the filter itself when the input is a unit step.

