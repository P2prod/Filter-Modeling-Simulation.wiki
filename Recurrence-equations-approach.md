# Recurrence equations approach
This chapter shows how to model an analog filter in a discrete way, so that it can be simulated with a spreadsheet program like EXCEL, for example. The distance between two consecutive values is called the sampling period and is denoted Te or Ts.

There are several methods for doing this, and the one I've chosen is the following:

each calculation step is represented as an element of a sequence $$u_n$$, $$y_n$$, etc. The derivative of u(t) is modeled by $$u_n - u_{n-1}$$ divided by Te, which is simply the time between two samples.
We therefore have $\frac{du( t)}{dt} = \frac{u_{n} -u_{n-1}}{Te}$ for the derivative of u and we do the same for that of y, and again the same for the second derivatives.

In EXCEL, this process is remarkably simple, but it is possible to model and simulate this method in non-spreadsheet software such as Scilab, Matlab, Mathcad and so on. In this case, the recurrence equation is used directly.

## 1st order filter recurrence equation :

## 2nd order filter recurrence equation :

The general form of the transfer function is :

$\displaystyle \frac{Y( p)}{U( p)} =\frac{a_{2} \cdotp p^{2} +a_{1} \cdotp p+a_{0}}{b_{2} \cdotp p^{2} +b_{1} \cdotp p+b_{0}}$


Let's develop

$\displaystyle Y( p) \cdotp \left( b_{2} \cdotp p^{2} +b_{1} \cdotp p+b_{0}\right) =U( p) \cdotp \left( a_{2} \cdotp p^{2} +a_{1} \cdotp p+a_{0}\right)$

$\displaystyle b_{2} \cdotp p^{2} \cdotp Y( p) +b_{1} \cdotp p\cdotp Y( p) +b_{0} \cdotp Y( p) =a_{2} \cdotp p^{2} \cdotp U( p) +a_{1} \cdotp p\cdotp U( p) +a_{0} \cdotp U( p)$

$\displaystyle b_{2} \cdotp \frac{d^{2} y( t)}{dt^{2}} +b_{1} \cdotp \frac{d y( t)}{dt} +b_{0} \cdotp y( t) =a_{2} \cdotp \frac{d^{2} u( t)}{dt^{2}} +a_{1} \cdotp \frac{du( t)}{dt} +a_{0} \cdotp u( t)$


Now, let's introduce Te (or Ts) that is the sampling preriod which represents the difference between two consecutive calculations, i.e. the time step:

$\frac{du( t)}{dt} = \frac{u_{n} -u_{n-1}}{Te}$

$\frac{d^{2} u( t)}{dt^{2}} = \left(\frac{\frac{u_{n} -u_{n-1}}{Te} -\frac{u_{n-1} -u_{n-2}}{Te}}{Te}\right)$

and do the same for y(t):

$\frac{dy( t)}{dt} = \frac{y_{n} -y_{n-1}}{Te}$

$\frac{d^{2} y( t)}{dt^{2}} = \left(\frac{\frac{y_{n} -y_{n-1}}{Te} -\frac{y_{n-1} -y_{n-2}}{Te}}{Te}\right)$

Then, the equation becomes:

$b_{2} \cdotp \left(\frac{\frac{y_{n} -y_{n-1}}{Te} -\frac{y_{n-1} -y_{n-2}}{Te}}{Te}\right) +b_{1} \cdotp \frac{y_{n} -y_{n-1}}{Te} +b_{0} \cdotp y_{n} =$
$a_{2} \cdotp \left(\frac{\frac{u_{n} -u_{n-1}}{Te} -\frac{u_{n-1} -u_{n-2}}{Te}}{Te}\right) +a_{1} \cdotp \frac{u_{n} -u_{n-1}}{Te} +a_{0} \cdotp u_{n}$

If we expand the equation and group the terms correctly, we end up with the following form, which is the recurrence equation:

$\displaystyle \boxed{y_{n} =A\cdotp y_{n-1} +B\cdotp y_{n-2} +C\cdotp u_{n} +D\cdotp u_{n-1} +E\cdotp u_{n-2}}$

with :

$A=\frac{2\cdotp \frac{b_{2}}{Te} +b_{1}}{\frac{b_{2}}{Te} +b_{1} +b_{0} \cdotp Te}$

$B=\frac{-\frac{b_{2}}{Te}}{\frac{b_{2}}{Te} +b_{1} +b_{0} \cdotp Te}$

$C=\frac{\frac{a_{2}}{Te} +a_{1} +a_{0} \cdotp Te}{\frac{b_{2}}{Te} +b_{1} +b_{0} \cdotp Te}$

$D=\frac{-2\cdotp \frac{a_{2}}{Te} -a_{1}}{\frac{b_{2}}{Te} +b_{1} +b_{0} \cdotp Te}$

$E=\frac{\frac{a_{2}}{Te}}{\frac{b_{2}}{Te} +b_{1} +b_{0} \cdotp Te}$

## Lead_lag filter recurrence equation :


## Filtered derivative function recurrence equation :



