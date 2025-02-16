
The transfer functions are presented with the filter parameters: time constants $$\tau$$ or T and damping coefficient z or $$\zeta$$.
In some cases, the transfer functions will use components such as R, L, C that form the filter. To know more about Laplace transforms see <https://lpsa.swarthmore.edu/LaplaceXform/FwdLaplace/LaplaceFuncs.html>

## 1st order filters
For RC filter, the time constant $$\displaystyle \tau = R \cdot C$$
### Low pass

$$\displaystyle H(s) = \frac{1}{1 + \tau \cdot s}$$

### High pass
$$\displaystyle H(s) = \frac{\tau \cdot s}{1 + \tau \cdot s}$$

## 2nd order filters
### Low pass
$$\displaystyle H(s) = \frac{1}{\tau^2 \cdot s^2 + 2 \cdot z \cdot  \tau \cdot s + 1}$$

### High pass
$$\displaystyle H(s) = \frac{\tau^2 \cdot s^2}{\tau^2 \cdot s^2 + 2 \cdot z \cdot  \tau \cdot s + 1}$$

## 3rd order filters
For 3rd-order filters, we use the weighting coefficients of s, $$s^2$$ and $$s^3$$ in both numerator and denominator.

$$\displaystyle H(s) = \frac{a_3 \cdot s^3 + a_2 \cdot s^2 + a_1 \cdot s + a_0}{b_3 \cdot s^3 + b_2 \cdot s^2 + b_1 \cdot s + b_0}$$

## Lead-lag filters
$$\displaystyle H(s) = \frac{1 + \tau_1 \cdot s}{1 + \tau_2 \cdot s}$$


 