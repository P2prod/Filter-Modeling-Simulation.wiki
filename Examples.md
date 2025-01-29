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

This function was obtained by inverse Laplace transformation. A lot of softwares are capable to do that (Python with SymPy, Matlab, Mathematica for example). The plot for T = 1.5s and z = 0.5 is given below:

![image](https://github.com/user-attachments/assets/26293078-8f86-4e10-9fcd-d1c2c68cbac6)

The initial value is 0 and the initial slope is 0. These values are used in the following calculations. They are intrinsically linked to the filter itself when the input is a unit step.

The code to get the theoterical function and this plot is given below in Python with Sympy:

```python
#-------------------------------------------------------------------------------
# Name:        2nd-order-low-pass filter unit step response with inverse_laplace sympy
# Purpose:
#
# Author:      Pascal
#-------------------------------------------------------------------------------
from sympy import *
s = symbols('s')
t, T, z = symbols('t T z', positive = True)
step = (1/(T**2*s**2 + 2*z*T*s + 1))*(1/s)
pulse = 1/(T**2*s**2 + 2*z*T*s + 1)
il_step = inverse_laplace_transform(step, s, t)
print("step = ",il_step)
il_pulse = inverse_laplace_transform(pulse, s, t)
print("pulse = ",il_pulse)

# Application numérique
from numpy import *
T = 1.5
z = 0.5
K = 1


# expression simplifiée des fonctions pour les valeurs numérique de T et z
step_simpl = (1/(T**2*s**2 + 2*z*T*s + 1))*(1/s)
pulse_simpl = 1/(T**2*s**2 + 2*z*T*s + 1)

il_step_simpl = inverse_laplace_transform(step_simpl, s, t)
print("step simplifiée = ", il_step_simpl)
il_pulse_simpl = inverse_laplace_transform(pulse_simpl, s, t)
print("pulse simplifiée = ",il_pulse_simpl)

# Tracé des résultats
import matplotlib.pyplot as plt

plt.figure(figsize=(10, 6))
t = linspace(0,30,200)
# y_step = -z*exp(-t*z/T)*sin(t*sqrt(1 - z**2)/T)/sqrt(1 - z**2) + 1 - exp(-t*z/T)*cos(t*sqrt(1 - z)*sqrt(z + 1)/T)
y_step = 1.0 - 0.577350269189626*exp(-0.333333333333333*t)*sin(0.577350269189626*t) - 1.0*exp(-0.333333333333333*t)*cos(0.577350269189626*t)
y_pulse = exp(-t*z/T)*sin(t*sqrt(1 - z**2)/T)/(T*sqrt(1 - z**2))
plt.plot(t,y_step, label='Step response')
# plt.plot(t,y_pulse, label='Impulse response')
plt.xlabel("t (s)")
plt.ylabel("y(t)")
plt.title("2nd-order-low-pass filter unit step response for T = 1.5 and z = 0.5")
# plt.title("Réponse indicielle et impulsionnelle d'un filtre passe-bas du second ordre")
plt.grid(True)
plt.legend()
plt.show()
```

***

It is possible to obtain the information using a numerical sover such as Runge-Kutta ode 45, which involves converting the second-order differential equation into a system of two first-order equations. This will be necessary, for example, if you are using a simulator which does not have a symbolic solver like Scilab for example. The different step of this conversion are given below:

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
Here's an example of code used by MATLAB:

```matlab
% Equation différentielle pour un filtre passe-bas d'ordre 2 avec ode45

% Déclaration des paramètres
T_value = 1.5;  % Valeur de T
z_value = 0.5;  % Valeur de z

% Définition de l'équation différentielle (en termes de dérivées premières)
% T^2*y''(t) + 2*z*T*y'(t) + y(t) = 1
% y' = v, T^2 * v' = 1 - 2*z*T*v - y

% Fonction représentant le système d'équations différentielles
ode = @(t, yv) [yv(2); (1 - 2*z_value*T_value*yv(2) - yv(1)) / T_value^2];

% Conditions initiales : y(0) = 0 et y'(0) = 0
initial_conditions = [0; 0];  % Utilisation de la pente calculée
% Cf. "Filtre_passe_bas_ordre_2_Calcul_de_dydt_en_0.m" pour le calcul

% Résolution de l'EDO avec ode45
[t_values, yv_values] = ode45(ode, [0 30], initial_conditions);

% Extraire la solution y(t) (la première composante de yv_values)
y_values = yv_values(:, 1);

% Tracé de la réponse indicielle
figure;
plot(t_values, y_values, 'LineWidth', 2);
title('Réponse indicielle du filtre passe-bas d''ordre 2');
xlabel('Temps (t)');
ylabel('Amplitude');
grid on;
legend(['Réponse: T=' num2str(T_value) ', z=' num2str(z_value)]);

% Code Matlab pour exporter les données vers Excel :
% ------------------------------------------------
% Extraire la solution y(t) (la première composante de yv_values)
y_values = yv_values(:, 1);

% Créer un tableau avec les données
data_table = table(t_values, y_values);

% Nom du fichier Excel
filename = '2nd_order_lo_pass_filter_step_response_data_ode_45.xlsx';

% Exporter les données dans le fichier Excel
writetable(data_table, filename);

% Afficher un message de confirmation
disp(['Les données ont été exportées vers ' filename]);
```
Here's an example of code used by SCILAB:

```scilab
// Réponse indicielle filtre passe-bas d'ordre 2
clear all;
// Déclaration des paramètres
T_value = 1.5;  // Constante T
z_value = 0.5;  // Facteur d'amortissement z

// Définition de l'équation différentielle
// T^2*y''(t) + 2*z*T*y'(t) + y(t) = 1
// y' = v, T^2 * v' = 1 - 2*z*T*v - y
function dydt = lowpass_dynamics(t, y)
    // y(1) = y(t), y(2) = y'(t)
    dydt = [y(2); (1 - 2*z_value*T_value*y(2) - y(1)) / T_value^2];
endfunction

// Conditions initiales : y(0) = 0 et y'(0) = 0
initial_conditions = [0; 0];  // Vecteur colonne pour y(0) et y'(0)

// Plage de temps pour la simulation
t_range = linspace(0, 30, 300);  // Génère 300 points entre 0 et 30
t0 = 0;
// Résolution de l'EDO avec ode()
solution = ode(initial_conditions,t0, t_range, lowpass_dynamics);  // Appel correct à ode()

// Extraction des résultats
t_values = t_range;          // Vecteur colonne des temps
y_values = solution(1, :);    // Première colonne : y(t)

// Tracé de la réponse indicielle
clf;
plot(t_values, y_values, 'LineWidth', 2);
title('Réponse indicielle du filtre passe-bas d''ordre 2');
xlabel('Temps (t)');
ylabel('Amplitude');
legend(['Réponse: T=' + string(T_value) + ', z=' + string(z_value)]);
```
Here's an example of code used by PYTHON:

```python
# Equation différentielle filtre passe-bas d'ordre 2 avec scipy

import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt
import pandas as pd

# Déclaration des paramètres
T_value = 1.5  # Valeur de T
z_value = 0.5  # Valeur de z

# Fonction représentant le système d'équations différentielles
def lowpass_ode(t, yv):
    dy = yv[1]
    dv = (1 - 2 * z_value * T_value * yv[1] - yv[0]) / T_value**2
    return [dy, dv]

# Conditions initiales
y0 = [0, 0]  # y(0) = 0, y'(0) = 0

# Plage de temps pour la résolution
t_span = (0, 30)
t_eval = np.linspace(t_span[0], t_span[1], 300)  # Points pour échantillonnage de la solution

# Résolution de l'EDO avec solve_ivp
solution = solve_ivp(lowpass_ode, t_span, y0, t_eval=t_eval, method='RK45')

t_values = solution.t
y_values = solution.y[0]  # Extraire y(t)

# Tracé de la réponse indicielle
plt.figure()
plt.plot(t_values, y_values, linewidth=2)
plt.title("Réponse indicielle du filtre passe-bas d'ordre 2")
plt.xlabel("Temps (t)")
plt.ylabel("Amplitude")
plt.grid()
plt.legend([f"Réponse: T={T_value}, z={z_value}"])
plt.show()

# Export dans un fichier csv (sans module supplémentaire : data.to_csv est natif)
data = pd.DataFrame({"Temps (t)": t_values, "Amplitude (y)": y_values})
filename = "2nd_order_lo_pass_filter_step_response_data_ode_45.csv"
data.to_csv(filename, index=False)


# Afficher un message de confirmation
print(f"Les données ont été exportées vers {filename}")


# Exporter les données vers Excel en xls
# data.to_excel nécessite le module openpyxl
data = pd.DataFrame({"Temps (t)": t_values, "Amplitude (y)": y_values})
filename = 'C:/Users/pplassard/Documents/Python_Files/2nd_order_lo_pass_filter_step_response_data_ode_45.xlsx'
data.to_excel(filename, index=False)

# Afficher un message de confirmation
print(f"Les données ont été exportées vers {filename}")
```

**A word about the state space modeling apprspace modeling approach (SSM)**

This approach is widely used in control system modelisation and simulation in industry.

I will give a very short example of code appling SSM in a simplified way throuh OpenModelica simultator with the following code:

```modelica
model SecondOrderLoPassFilter
  parameter Real K=1.0;
  parameter Real T=5.0;
  parameter Real z = 0.5;
  Real u;
  Real x1;
  Real x2;
  Real y;
equation
  u=1.0;
  der(x1) = x2;
  der(x2) = -(1/T^2)*x1 - (2*z/T)*x2 + (K/T^2)*u;
  y = x1;
end SecondOrderLoPassFilter;
```

Admire the compactness of this code!

OpenModelica is a powerfull opensource multi-physics simullator, where it is possible to developp its own codes and functional blocks


### Second order high pass filter
The principle used to validate the filter is as follows:

![image](https://github.com/user-attachments/assets/16171906-be47-4233-b899-81376436ffd6)



