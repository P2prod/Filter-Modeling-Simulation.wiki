# Introduction

The principle used to validate the filter is as follows:

![image](https://github.com/user-attachments/assets/16171906-be47-4233-b899-81376436ffd6)

The filter that is the subject of this article is simple in practice, since it can be made using 3 basic electronic components: a resistor, a capacitor and an inductor and a DC power supply.

However, the mathematical theory behind it is quite complex.

In general, this type of filter is validated by applying a unit step to the input and observing the output to check that the results are consistent with the theory. It is also possible to use a unit pulse (impulse response) or even a ramp instead.

This article will only deal with the case of the step response.

_Remark: All the code examples presented in this document can be applied to the low-pass filter by modifying the numerator whic becomes simply 1._


