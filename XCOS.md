XCOS is SCILAB's graphical editor. It's the free equivalent of SimuLink.

## Below, we present the lead-lag filter schematic using function blocks:

1 - With transfer function

![Lead Lag Filter with XCOS](https://github.com/user-attachments/assets/2f558d60-834f-4859-b6b1-24c579dd66a6)


2 - With the dedicated state space block

![Lead Lag Filter with state space modeling approach](https://github.com/user-attachments/assets/e17d15ae-082d-4a8e-a45c-653b4c3dc6a2)


u(t) and y(t) plots:

![XCOS_Lead_Lag_filter_unit_step_response](https://github.com/user-attachments/assets/eac4313c-f317-4493-8999-51a1f94fff0a)


## Analysis of a 1st order filter by its unit step response with State Space Modeling approach

For a 1st order filter, it is very simple and this approach is not really needed. _But I give it below as an example_.

As usual, we start from the transfer function : $\displaystyle \frac{Y(p)}{U(p)}=\frac{K}{1+\tau .p}$ where p is the Laplace variable, K the gain and $\tau$ is the time-constant of the filter .

This transfer function gives in time domain : $\displaystyle (1):  \tau . {dy(t) \over dt}+y(t)=K.u(t)$

Let's remind the SSM philosophy (see [State Space Modeling](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/State-Space-Modeling-(SSM)) to get an exhaustive presentation) :

* we need to get the vector : $\displaystyle \binom{x'}{y}$
* Let's write $\displaystyle y(t) = x$ and $u(t) = u
$
* Then (1) can be write as follows : $\displaystyle (2): \tau . x'+x=K.u$
* Let's isolate x' : $\displaystyle x'=\frac{K.u-x}{\tau}$
* Finally we get the following system:
1. $\displaystyle x'=\frac{K.u - x}{\tau}$
2. $\displaystyle y=x$

In this way, we obtain the following SSM diagram:

![1s_order_SSM_diagram](https://github.com/user-attachments/assets/9a906b3a-3cd7-4151-91fa-4683cf553ee2)


The response curve is the following one:

![Unit_step_response_SCILAB (1)](https://github.com/user-attachments/assets/db222e74-cc04-4965-bd53-e952682eed07)


