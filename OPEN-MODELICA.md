OpenModelica is free software for numerical simulations of physical systems.

Based on the Modelica modelling language, it enables causal modelling (functional diagram) or acausal modelling (structural diagram), simulation, optimisation and analysis of complex physical systems, including electrical, mechanical, thermal, pneumatic, chemical, hydraulic, etc. domains.) This is its main strength.

It is possible to simulate a module (.mo) with is in fact a script like Pyhon or Matlab do, or to simulate a functional diagram made of several blocks inked together in the same way than Simulink or Xcos.

Another major advantage of OpenModelica is that you can create your own custom blocks using its integrated modelling language based on the State Space Modeling concept.

Like SCILAB and MATLAB, OpenModelica has a graphical environment for creating and simulating circuits from functional blocks.

OpenModelica also has a community that actively pursues the development of the software, notably through a non-profit organisation.

The software is used by both the academic world (because it is free) and the industrial sector, with major accounts such as EDF in France.

_**The code which simulates filters is always done with the State Space Modeling Approach.**_

Let's take the lead-lag filter which is our demonstration filter:

### This filter is modelled as follows using the SSM approach:

* u is the filter input,
* y is the filter output,
* x is the state variable (it is an intermediate variable defining the filter and used to from the characteristic system of the SSM approach)

The system of équations for the lead-lag filter is the following one:

* $\displaystyle \frac{dx}{dt}=\frac{u - x}{\tau_2}$

* $y=x+\frac{\tau_1}{\tau_2} \cdot (u-x)$

See the [SSM page](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/State-Space-Modeling-(SSM)) for the demonstration.

# Example of module lead-lag.mo
```modelica
block Lead_Lag_Basic
  parameter Real T1 "Numerator time constant";
  parameter Real T2 "Denominator time constant";
protected
  Real x;
public
  Modelica.Blocks.Interfaces.RealInput u annotation(
    Placement(transformation(origin = {-120, 0}, extent = {{-20, -20}, {20, 20}}), iconTransformation(origin = {-113, -1}, extent = {{-13, -13}, {13, 13}})));
  Modelica.Blocks.Interfaces.RealOutput y annotation(
    Placement(transformation(origin = {110, 0}, extent = {{-10, -10}, {10, 10}}), iconTransformation(origin = {110, 0}, extent = {{-10, -10}, {10, 10}})));
equation
  der(x) = (u - x)/T2;
  y = x + T1/T2*(u - x);
  annotation(
    Icon(graphics = {Rectangle(lineColor = {0, 0, 255}, fillColor = {213, 219, 255}, fillPattern = FillPattern.Solid, lineThickness = 0.5, extent = {{-100, 100}, {100, -100}}), Text(origin = {1, 16}, extent = {{-47, 12}, {47, -12}}, textString = "1 + T1 p"), Text(origin = {2, -12}, extent = {{-50, 12}, {50, -12}}, textString = "1 + T2 p"), Line(origin = {9, 0}, points = {{-43, 0}, {27, 0}}), Text(origin = {-83, 14}, extent = {{-17, 0}, {17, -26}}, textString = "u"), Text(origin = {82, 3}, extent = {{24, -11}, {-24, 11}}, textString = "y"), Text(origin = {-5, 120}, textColor = {0, 0, 255}, extent = {{-55, 18}, {55, -18}}, textString = "%name")}));
end Lead_Lag_Basic;
```

  