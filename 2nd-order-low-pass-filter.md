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

$\displaystyle y(t) = 1 - e^{-\frac{z}{T}t}\left[\cosh\left(\frac{t}{T}\sqrt{z^2-1}\right) + \frac{z}{\sqrt{z^2-1}}\sinh\left(\frac{t}{T}\sqrt{z^2-1}\right)\right]$

Simplification with z = 0.5 and T = 1.5 s :

$\displaystyle y(t) = 1.0 - 0.577 \cdot e^{-0.333 \cdot t} \cdot \sin{\left( 0.577 \cdot t \right)} - 1.0 \cdot e^{-0.333 \cdot t} \cdot \cos{\left( 0.577 \cdot t \right)}$

Warning! For z = 1, the formula is : 

$\displaystyle y(t) = 1 - e^{-\frac{t}{T}}\left(1+\frac{t}{T}\right)$

$z$ : damping factor

$T$ : time constant ($T = 1/\omega$)

This function was obtained by inverse Laplace transformation. A lot of softwares are capable to do that (Python with SymPy, Matlab, Mathematica for example). The plot for T = 1.5s and z = 0.5 is given below:

![image](https://github.com/user-attachments/assets/26293078-8f86-4e10-9fcd-d1c2c68cbac6)

The initial value is 0 and the initial slope is 0. These values are used in the following calculations. They are intrinsically linked to the filter itself when the input is a unit step.

See more with this Jupyter Notebook : [Second order low pass filter theory.ipynb](https://github.com/P2prod/Filter-Modeling-Simulation/blob/main/Second%20order%20low%20pass%20filter%20theory.ipynb)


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

It is possible to obtain the information using a numerical solver such as Runge-Kutta ode 45, which involves converting the second-order differential equation into a system of two first-order equations. This will be necessary, for example, if you are using a simulator which does not have a symbolic solver like Scilab for example. The different step of this conversion are given below:

**_Initial differential equation_**

The differential equation of the 2nd order low-pass filter is given by :

$\displaystyle T^{2} \cdot \frac{d^{2} y(t)}{dt^{2}} +2zT\cdot \frac{dy(t)}{dt} +y(t)=1$

**_Transformation into a system of first-order equations_**

To solve this equation numerically, we transform it into a system of first-order differential equations.

By posing:

$\displaystyle v(t)=\frac{dy(t)}{dt}$

we obtain the following relationships:

$\displaystyle \frac{dy(t)}{dt} =v(t)$

$\displaystyle T^{2} \cdot \frac{dv(t)}{dt} =1-2zT\cdot v(t)-y(t)$

By insulating:

$\displaystyle \frac{dv(t)}{dt}$

we get:

$\displaystyle \frac{dv(t)}{dt} =\frac{1-2zT\cdot v(t)-y(t)}{T^{2}}$

**_Vector-based system_**

We can write this system in vector form by introducing the following state vector:

$$\displaystyle 
{y} (t)=\begin{bmatrix}
y(t)\\\
v(t)
\end{bmatrix}
$$

The system of equations becomes:

$$\displaystyle 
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

$\displaystyle y(0)=0,\ \ v(0)=\frac{dy(0)}{dt} =0$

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

**A word about the state space modeling approach (SSM)**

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

# Influence of z on the step response
Low values of z (z<1) generates oscillations. 

![2nd order low pass Filter Step - multipe z response plot](https://github.com/user-attachments/assets/a6dd012f-a62a-47b4-8363-cab8c4ebe59f)

The Python code to plot the curves:

```python
#-------------------------------------------------------------------------------
# Name:       2nd order low pass Filter Step - multipe z response plot
# Created:     12/03/2025
#-------------------------------------------------------------------------------

import control as ct
import numpy as np
import matplotlib.pyplot as plt

T = 1.5
z_values = [0.2, 0.5, 0.7, 1.5, 3]  # Liste des valeurs de z

# Créer une variable 's' pour les opérations algébriques sur les systèmes SISO
s = ct.tf('s')

# Définir l'intervalle de temps
T_sim = np.linspace(0, 100, 1000)  # de 0 à 10 s avec 1000 points

plt.figure(figsize=(10, 6))

for z in z_values:
    H = 1 / (T**2 * s**2 + 2 * z * T * s + 1)  # Fonction de transfert
    t, y = ct.step_response(H, T=T_sim)  # Calcul de la réponse indicielle
    plt.plot(t, y, label=f'z={z}')  # Tracé de la courbe

# Personnalisation du graphique
plt.grid(True)
plt.legend()
plt.title('Réponse indicielle pour différentes valeurs de z')
plt.xlabel('Temps (s)')
plt.ylabel('Amplitude')

# Affichage du graphique
plt.show()
```
