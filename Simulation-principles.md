A filter is characterised by its response to a stimulus injected at its input. The most common input signals are:
* steps, 
* pulses,
* periodic signals (sine, cosine, square, sawtooth, etc.). 

The two most commonly used are the **step** and the **pulse**. All modelling/simulation software comes with these ‘ready-to-use’ functions as standard, either natively or in an additional module or package in the case of Python.

I personally use echelon and implusion in this blog.

Among the software used for the examples, there are two families: 
- freeware such as SCILAB, XCOS, PYTHON, OPEN MODELICA, OCTAVE,
- MATLAB, SIMULINK, MATHCAD, MATHEMATICA, MAPLE, EXCEL.

There are others that I won't go into here.

Some softwares ar capable to solve equations or systems of equation symbolically.

Some software packages are capable of solving equations or systems of equations symbolically. Its is the case of MATLAB (with Syms module), PYTON (with SymPy package), MAPLE (natively) MATHEMATICA (natively), MATHCAD (natively). With these software packages, it is possible to process filters of order 2 or higher directly, whereas with the others it is necessary to convert a filter of order 2, for example, into a system of two equations of order 1. 
The symbolic results may differ when the filters processed are very complicated. I must emphasise that PYTHON with SymPy does very well. I'll give a few complex examples to illustrate this.