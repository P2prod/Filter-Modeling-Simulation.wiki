XCOS is SCILAB's graphical editor. It's the free equivalent of SimuLink.

# Below, we present the lead-lag filter schematic using function blocks:

1 - With transfer function

![Lead Lag Filter with XCOS](https://github.com/user-attachments/assets/2f558d60-834f-4859-b6b1-24c579dd66a6)


2 - With the dedicated state space block

![Lead Lag Filter with state space modeling approach](https://github.com/user-attachments/assets/e17d15ae-082d-4a8e-a45c-653b4c3dc6a2)


u(t) and y(t) plots:

![XCOS_Lead_Lag_filter_unit_step_response](https://github.com/user-attachments/assets/eac4313c-f317-4493-8999-51a1f94fff0a)


# Analysis of the filter by its unit step response with State Space Modeling approach

=== Analysis of the filter by its unit step response with State Space Modeling approach ===
For a 1st order filter it is very simple and this approach is not really justified. I give it below as an example.

As usual, we start from the transfer function : <math>\frac{Y(p)}{U(p)}=\frac{K}{1+\tau .p}</math> where p is the Laplace variable, K the gain and <math>\tau</math> is the time-constant of the filter .

This transfer function gives in time domain : <math>(1):  \tau . {dy(t) \over dt}+y(t)=K.u(t)</math>

Let's remind the SSM philosophy (see [[State Space Modeling]] to get an exhaustive presentation) :

* we need to get the vector : <math>\binom{x'}{y}</math>
* Let's write <math>y(t) = x</math> and <math>u(t) = u
</math>
* Then (1) can be write as follows : <math>(2): \tau . x'+x=K.u</math>
* Let's isolate x' : <math>x'=\frac{K.u-x}{\tau}</math>
* Finally we get :<math>\begin{cases} x'=\frac{K.u - x}{\tau} \\ y=x \\ \end{cases}</math>

In this way, we obtain the following SSM diagram:
[[Fichier:1s_order_SSM_diagram.png|néant|cadre]]
The response curve is the following one:
[[Fichier:Unit_step_response_SCILAB.png|néant|vignette|485x485px]]
