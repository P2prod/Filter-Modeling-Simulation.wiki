This page presents scripts written in the different languages of the software presented, so that they can be easily compared. 
For Simulink and Xcos, functional diagrams will be presented, as these two software packages are graphical editors that can be used to link elementary functional blocks together.

The filters used in these examples are:
* the lead-lag filter which is a first order filter with a numerator different from 1,
* the 2nd order filter (low and high pass)

## Case of Lead-lag filter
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

## Case of 2nd order filter

Its transfer function is reminded below:


The associated ode is the following one: