# Recurrence equations approach
This chapter shows how to model an analog filter in a discrete way, so that it can be simulated with a spreadsheet program like EXCEL, for example. The distance between two consecutive values $$dt$$ is called the sampling period and is denoted Te or Ts.

There are several methods for doing this, and the one I've chosen is the following:

each calculation step is represented as an element of a sequence $$u_n$$, $$y_n$$, etc. The derivative of u(t) is modeled by $$u_n - u_{n-1}$$ divided by Te, which is simply the time between two samples: $$Te = dt = t_n - t_{n-1}$$.
We therefore have $\frac{du( t)}{dt} = \frac{u_{n} -u_{n-1}}{Te}$ for the derivative of u and we do the same for that of y, and again the same for the second derivatives.

In EXCEL, this process is remarkably simple, but it is possible to model and simulate this method in non-spreadsheet software such as Scilab, Matlab, Mathcad and so on. In this case, the recurrence equation is used directly.

## 1st order filter recurrence equation :
Let's start from the transfer function:

$\displaystyle H( p) =\frac{1}{1+T\cdotp p}$

So, we have:

$\displaystyle \frac{Y( p)}{U( p)} =\frac{1}{1+T\cdotp p}$

$\displaystyle Y( p) \cdotp ( 1+T\cdotp p) =U( p) $

$\displaystyle Y( p) \cdotp T\cdotp p+Y( p) =\ U( p) $

$\displaystyle T\cdotp \frac{dy( t)}{dt} +y( t) =u( t)$

Now, let's introduce Te (or Ts) that is the sampling preriod which represents the difference between two consecutive calculations, i.e. the time step:

$\displaystyle T\cdotp \frac{y_{n} -y_{n-1}}{Te} +y_{n-1} =u_{n-1}$

The final equation is:

$\displaystyle \boxed{y_{n} =\left( 1-\frac{Te}{T}\right) \cdotp y_{n-1} +\frac{Te}{T} \cdotp u_{n-1}}$

## 2nd order filter recurrence equation :

The general form of the transfer function is :

$\displaystyle \displaystyle \frac{Y( p)}{U( p)} =\frac{a_{2} \cdotp p^{2} +a_{1} \cdotp p+a_{0}}{b_{2} \cdotp p^{2} +b_{1} \cdotp p+b_{0}}$


Let's develop

$\displaystyle Y( p) \cdotp \left( b_{2} \cdotp p^{2} +b_{1} \cdotp p+b_{0}\right) =U( p) \cdotp \left( a_{2} \cdotp p^{2} +a_{1} \cdotp p+a_{0}\right)$

$\displaystyle b_{2} \cdotp p^{2} \cdotp Y( p) +b_{1} \cdotp p\cdotp Y( p) +b_{0} \cdotp Y( p) =a_{2} \cdotp p^{2} \cdotp U( p) +a_{1} \cdotp p\cdotp U( p) +a_{0} \cdotp U( p)$

$\displaystyle b_{2} \cdotp \frac{d^{2} y( t)}{dt^{2}} +b_{1} \cdotp \frac{d y( t)}{dt} +b_{0} \cdotp y( t) =a_{2} \cdotp \frac{d^{2} u( t)}{dt^{2}} +a_{1} \cdotp \frac{du( t)}{dt} +a_{0} \cdotp u( t)$


Now, let's introduce Te (or Ts) that is the sampling preriod which represents the difference between two consecutive calculations, i.e. the time step:

$\displaystyle \frac{du( t)}{dt} = \frac{u_{n} -u_{n-1}}{Te}$

$\displaystyle \frac{d^{2} u( t)}{dt^{2}} = \left(\frac{\frac{u_{n} -u_{n-1}}{Te} -\frac{u_{n-1} -u_{n-2}}{Te}}{Te}\right)$

and do the same for y(t):

$\displaystyle \frac{dy( t)}{dt} = \frac{y_{n} -y_{n-1}}{Te}$

$\displaystyle \frac{d^{2} y( t)}{dt^{2}} = \left(\frac{\frac{y_{n} -y_{n-1}}{Te} -\frac{y_{n-1} -y_{n-2}}{Te}}{Te}\right)$

Then, the equation becomes:

$\displaystyle b_{2} \cdotp \left(\frac{\frac{y_{n} -y_{n-1}}{Te} -\frac{y_{n-1} -y_{n-2}}{Te}}{Te}\right) +b_{1} \cdotp \frac{y_{n} -y_{n-1}}{Te} +b_{0} \cdotp y_{n} =$
$\displaystyle a_{2} \cdotp \left(\frac{\frac{u_{n} -u_{n-1}}{Te} -\frac{u_{n-1} -u_{n-2}}{Te}}{Te}\right) +a_{1} \cdotp \frac{u_{n} -u_{n-1}}{Te} +a_{0} \cdotp u_{n}$

If we expand the equation and group the terms correctly, we end up with the following form, which is the recurrence equation:

$\displaystyle \boxed{y_{n} =A\cdotp y_{n-1} +B\cdotp y_{n-2} +C\cdotp u_{n} +D\cdotp u_{n-1} +E\cdotp u_{n-2}}$

with :

$\displaystyle A=\frac{2\cdotp \frac{b_{2}}{Te} +b_{1}}{\frac{b_{2}}{Te} +b_{1} +b_{0} \cdotp Te}$

$\displaystyle B=\frac{-\frac{b_{2}}{Te}}{\frac{b_{2}}{Te} +b_{1} +b_{0} \cdotp Te}$

$\displaystyle C=\frac{\frac{a_{2}}{Te} +a_{1} +a_{0} \cdotp Te}{\frac{b_{2}}{Te} +b_{1} +b_{0} \cdotp Te}$

$\displaystyle D=\frac{-2\cdotp \frac{a_{2}}{Te} -a_{1}}{\frac{b_{2}}{Te} +b_{1} +b_{0} \cdotp Te}$

$\displaystyle E=\frac{\frac{a_{2}}{Te}}{\frac{b_{2}}{Te} +b_{1} +b_{0} \cdotp Te}$

## Lead_lag filter recurrence equation :

$\displaystyle H( p) =\frac{1+T1\cdotp p}{1+T2\cdotp p}$

$\displaystyle \frac{Y( p)}{U( p)} =\frac{1+T1\cdotp p}{1+T2\cdotp p}$

$\displaystyle Y( p) \cdotp ( 1+T2\cdotp p) =U( p) \cdotp ( 1+T1\cdotp p)$

$\displaystyle Y( p) \cdotp T2\cdotp p+Y( p) =\ U( p) \cdotp T1\cdotp p+U( p)$

$\displaystyle T2\cdotp \frac{dy( t)}{dt} +y( t) =T1\cdotp \frac{du( t)}{dt} +u( t)$

$\displaystyle T2\cdotp \frac{y_{n} -y_{n-1}}{Te} +y_{n-1} =T1\cdotp \frac{u_{n} -u_{n-1}}{Te} +u_{n-1}$

$\displaystyle \boxed{y_{n} =\left( 1-\frac{Te}{T2}\right) \cdotp y_{n-1} +\frac{T1}{T2} \cdotp u_{n} +\frac{Te-T1}{T2} \cdotp u_{n-1}}$


## Filtered derivative function recurrence equation :
The transfer function of the filtered derivative function is the following one :

$\displaystyle S=\frac{\ T_{1} \cdot p}{\ 1+\ T_{2} \cdot p} \cdot E$ with E the filter input, S the filter output and p the Laplace variable

This transfer function is converted in the time domain in the following equation :

$\displaystyle {\ T_{1} \cdot \frac{de}{dt} \ =\ T_{2} \cdot \frac{ds}{dt} +s}$

Let assume :

$\displaystyle \frac{de}{dt} =\ \frac{e_{n} -e_{n-1}}{T_{e}}$  and  $$\frac{ds}{dt} =\ \frac{s_{n} -s_{n-1}}{T_{e}}$$

Then, the function becomes: 

$\displaystyle T_{1} \cdot \frac{e_{n} -e_{n-1}}{T_{e}} \ =\ T_{2} \cdot \ \frac{s_{n} -s_{n-1}}{T_{e}} +s_{n-1}$

Now, if we expand this equation, we get:

$\displaystyle s_{n} =\frac{T_{1}}{T_{2}} \cdot e_{n} -\frac{T_{1}}{T_{2}} \cdot e_{n-1} +\frac{T_{2} -Te}{T_{2}} \cdot s_{n-1}$

That is: 

$\displaystyle \textcolor[rgb]{1,1,1}{\boxed{s_{n} =a\cdot e_{n} +b\cdot e_{n-1} +c\cdot s_{n-1}}}$ 

with 

$\displaystyle \boxed{a=\frac{T_{1}}{T_{2}}}$   
$\displaystyle b=-\frac{T_{1}}{T_{2}}$   
$\displaystyle c=\frac{T_{2} -Te}{T_{2}}$

### Alternative
The transfer function of the filtered derivative function is the following one :

$\displaystyle \boxed{S=\frac{\ T_{1} \cdot p}{\ 1+\ T_{2} \cdot p} \cdot E}$

with E = input and S = output, p is the Laplace variable.

This transfer function is converted in the time domain in the following equation :

$\displaystyle \boxed{\ T_{1} \cdot \frac{de}{dt} \ =\ T_{2} \cdot \frac{ds}{dt} +s} $

Let assume :

$\displaystyle \boxed{\frac{de}{dt} =\ \frac{e_{n} -e_{n-1}}{T_{e}}} \ and\ \boxed{\frac{ds}{dt} =\ \frac{s_{n} -s_{n-1}}{T_{e}}}$

where $\displaystyle T_{e}$ is the sampling period.

If we inject these assumptions, then we get :

$\displaystyle \boxed{\ T_{1} \cdot \frac{e_{n} -e_{n-1}}{T_{e}} \ =\ T_{2} \cdot \ \frac{s_{n} -s_{n-1}}{T_{e}} +s_{n}}$

Then, if we expand this equation, we get:

$\displaystyle \boxed{s_{n} =\frac{T_{1}}{T_{2} +T_{e}} \cdot e_{n} -\frac{T_{1}}{T_{2} +T_{e}} \cdot e_{n-1} +\frac{T_{2}}{T_{2} +T_{e}} \cdot s_{n-1}}$

Then, we have :

$\displaystyle \textcolor[rgb]{1,1,1}{\boxed{s_{n} =a\cdot e_{n} +b\cdot e_{n-1} +c\cdot s_{n-1}}}$

with : 

$\displaystyle \boxed{a=\frac{T_{1}}{T_{2} +T_{e}}}$ 

$\displaystyle \boxed{b=-\frac{T_{1}}{T_{2} + T_{e}}}$  

$\displaystyle \boxed{c=\frac{T_{2}}{T_{2} +T_{e}}}$
