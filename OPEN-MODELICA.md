OpenModelica is free software for numerical simulations of physical systems.

Based on the Modelica modelling language, it enables causal modelling (functional diagram) or acausal modelling (structural diagram), simulation, optimisation and analysis of complex physical systems, including electrical, mechanical, thermal, pneumatic, chemical, hydraulic, etc. domains.) This is its main strength.

It is possible to simulate a module (.mo) with is in fact a script like Pyhon or Matlab do, or to simulate a functional diagram made of several blocks inked together in the same way than Simulink or Xcos.

Another major advantage of OpenModelica is that you can create your own custom blocks using its integrated modelling language based on the State Space Modeling concept.

Like SCILAB and MATLAB, OpenModelica has a graphical environment for creating and simulating circuits from functional blocks.

OpenModelica also has a community that actively pursues the development of the software, notably through a non-profit organisation.

The software is used by both the academic world (because it is free) and the industrial sector, with major accounts such as EDF in France.

_**The code which simulates filters is always done with the State Space Modeling Approach.**_

### Let's take the lead-lag filter which is our demonstration filter:

**This filter is modelled as follows using the SSM approach:**

* u is the filter input,
* y is the filter output,
* x is the state variable (it is an intermediate variable defining the filter and used to from the characteristic system of the SSM approach)

**The system of équations for the Lead-lag filter is the following one:**

* $\displaystyle \frac{dx}{dt}=\frac{u - x}{\tau_2}$

* $y=x+\frac{\tau_1}{\tau_2} \cdot (u-x)$

_See the [SSM page](https://github.com/P2prod/Filter-Modeling-Simulation/wiki/State-Space-Modeling-(SSM)) for the demonstration._

# Example of module LeadlagFilter.mo
```modelica
model LeadlagFilter
  parameter Real T1 = 10.0;
  parameter Real T2 = 5.0;
  Real u;
  Real x;
  Real y;
equation
  u=1.0;
  der(x) = (u - x)/T2;
  y = x + T1/T2*(u - x);  
end LeadlagFilter;
```

![image](https://github.com/user-attachments/assets/d53cba6c-e1f7-4256-aef7-aaa764e01659)
  