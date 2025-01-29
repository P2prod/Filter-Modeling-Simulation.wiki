# Page de test

## encadré : 
`y(t) = 2t + 1`

autre méthode : 
```y(t) = 2t + 1```

3è méthode :
| Formule           |
|-------------------|
| y(t) = 2t + 1     |

***

$\displaystyle d^2Heaviside(t) \over dt^2=dDirac(t) \over dt$

$\displaystyle \frac{d^2Heaviside(t)}{dt^2} = \frac{dDirac(t)}{dt}$


***

**_Initial differential equation_**

The differential equation of the 2nd order low-pass filter is given by :

$T^{2} \cdot \frac{d^{2} y(t)}{dt^{2}} +2zT\cdot \frac{dy(t)}{dt} +y(t)=1$

**_Transformation into a system of first-order equations_**

To solve this equation numerically, we transform it into a system of first-order differential equations.

By posing:

$v(t)=\frac{dy(t)}{dt}$

we obtain the following relationships:

$\frac{dy(t)}{dt} =v(t)$

$T^{2} \cdot \frac{dv(t)}{dt} =1-2zT\cdot v(t)-y(t)$

By insulating:

$\frac{dv(t)}{dt}$

we get:

$\frac{dv(t)}{dt} =\frac{1-2zT\cdot v(t)-y(t)}{T^{2}}$

**_Vector-based system_**

We can write this system in vector form by introducing the following state vector:

$$
{y} (t)=\begin{bmatrix}
y(t)\\\
v(t)
\end{bmatrix}
$$

The system of equations becomes:

$$
\frac{d\mathbf{y} (t)}{dt} =\begin{bmatrix}
\frac{dy(t)}{dt}\\\
\frac{dv(t)}{dt}
\end{bmatrix} =\begin{bmatrix}
v(t)\\\
\frac{1-2zT\cdot v(t)-y(t)}{T^{2}}
\end{bmatrix}
$$

**_Initial conditions_**

The initial conditions of the system are given by :

$y(0)=0,\ \ v(0)=\frac{dy(0)}{dt} =0$

**_Correspondence with Matlab function_**

In Matlab, this is translated into the following definition of the ode function:

`ode = @(t, yv) [yv(2); (1 - 2*z_value*T_value*yv(2) - yv(1)) / T_value^2];`


***

$\displaystyle y(t)=\frac{e^{-\frac{t \left( z + \sqrt{(z - 1)(z + 1)} \right)}{T}} \left( z + \sqrt{(z - 1)(z + 1)} \right)}{2 \sqrt{(z - 1)(z + 1)}}
-\frac{e^{-\frac{t \left( z - \sqrt{(z - 1)(z + 1)} \right)}{T}} \left( z - \sqrt{(z - 1)(z + 1)} \right)}{2 \sqrt{(z - 1)(z + 1)}}$


