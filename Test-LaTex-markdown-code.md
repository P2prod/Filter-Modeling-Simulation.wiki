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

**_Équation différentielle de départ_**

L'équation différentielle du filtre passe-bas d'ordre 2 est donnée par :

$T^{2} \cdot \frac{d^{2} y(t)}{dt^{2}} +2zT\cdot \frac{dy(t)}{dt} +y(t)=1$

**_Transformation en système d'équations du premier ordre_**

Pour résoudre numériquement cette équation, nous la transformons en un système d'équations différentielles du premier ordre.

En posant: 

$v(t)=\frac{dy(t)}{dt}$

on obtient les relations suivantes :

$\frac{dy(t)}{dt} =v(t)$

$T^{2} \cdot \frac{dv(t)}{dt} =1-2zT\cdot v(t)-y(t)$

En isolant :

$\frac{dv(t)}{dt}$

on obtient :

$\frac{dv(t)}{dt} =\frac{1-2zT\cdot v(t)-y(t)}{T^{2}}$

**_Système sous forme vectorielle_**

Nous pouvons écrire ce système sous forme vectorielle en introduisant le vecteur d'état suivant :

$$
{y} (t)=\begin{bmatrix}
y(t)\\\
v(t)
\end{bmatrix}
$$

Le système d'équations devient alors :

$$
\frac{d\mathbf{y} (t)}{dt} =\begin{bmatrix}
\frac{dy(t)}{dt}\\\
\frac{dv(t)}{dt}
\end{bmatrix} =\begin{bmatrix}
v(t)\\\
\frac{1-2zT\cdot v(t)-y(t)}{T^{2}}
\end{bmatrix}
$$

Conditions initiales
Les conditions initiales du système sont données par :

$y(0)=0,\ \ v(0)=\frac{dy(0)}{dt} =0$

**_Correspondance avec la fonction Matlab_**

En Matlab, cette écriture est traduite par la définition suivante de la fonction ode :

matlab :
`ode = @(t, yv) [yv(2); (1 - 2*z_value*T_value*yv(2) - yv(1)) / T_value^2];`
