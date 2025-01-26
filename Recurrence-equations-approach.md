# Recurrence equations approach


## 2nd order filter recurrence equation :

$\displaystyle \frac{Y( p)}{U( p)} =\frac{a_{2} \cdotp p^{2} +a_{1} \cdotp p+a_{0}}{b_{2} \cdotp p^{2} +b_{1} \cdotp p+b_{0}}$

$\displaystyle Y( p) \cdotp \left( b_{2} \cdotp p^{2} +b_{1} \cdotp p+b_{0}\right) =U( p) \cdotp \left( a_{2} \cdotp p^{2} +a_{1} \cdotp p+a_{0}\right)$

$\displaystyle b_{2} \cdotp p^{2} \cdotp Y( p) +b_{1} \cdotp p\cdotp Y( p) +b_{0} \cdotp Y( p) =a_{2} \cdotp p^{2} \cdotp U( p) +a_{1} \cdotp p\cdotp U( p) +a_{0} \cdotp U( p)$

$\displaystyle b_{2} \cdotp \frac{d^{2} y( t)}{dt^{2}} +b_{1} \cdotp \frac{d y( t)}{dt} +b_{0} \cdotp y( t) =a_{2} \cdotp \frac{d^{2} u( t)}{dt^{2}} +a_{1} \cdotp \frac{du( t)}{dt} +a_{0} \cdotp u( t)$

$b_{2} \cdotp \left(\frac{\frac{y_{n} -y_{n-1}}{Te} -\frac{y_{n-1} -y_{n-2}}{Te}}{Te}\right) +b_{1} \cdotp \frac{y_{n} -y_{n-1}}{Te} +b_{0} \cdotp y_{n} =$
$a_{2} \cdotp \left(\frac{\frac{u_{n} -u_{n-1}}{Te} -\frac{u_{n-1} -u_{n-2}}{Te}}{Te}\right) +a_{1} \cdotp \frac{u_{n} -u_{n-1}}{Te} +a_{0} \cdotp u_{n}$

$\displaystyle \boxed{y_{n} =A\cdotp y_{n-1} +B\cdotp y_{n-2} +C\cdotp u_{n} +D\cdotp u_{n-1} +E\cdotp u_{n-2}}$

with :

$A=\frac{2\cdotp \frac{b_{2}}{Te} +b_{1}}{\frac{b_{2}}{Te} +b_{1} +b_{0} \cdotp Te}$

$B=\frac{-\frac{b_{2}}{Te}}{\frac{b_{2}}{Te} +b_{1} +b_{0} \cdotp Te}$

$C=\frac{\frac{a_{2}}{Te} +a_{1} +a_{0} \cdotp Te}{\frac{b_{2}}{Te} +b_{1} +b_{0} \cdotp Te}$

$D=\frac{-2\cdotp \frac{a_{2}}{Te} -a_{1}}{\frac{b_{2}}{Te} +b_{1} +b_{0} \cdotp Te}$

$E=\frac{\frac{a_{2}}{Te}}{\frac{b_{2}}{Te} +b_{1} +b_{0} \cdotp Te}$

# Example :



