To analyze a filter, different types of analysis are available, depending on the filter's use:
- **temporal analysis** : a temporal stimulus is injected at the filter input and the filter output is analyzed as a function of time.
- **frequency analysis**: an alternating signal is injected at the filter input, whose frequency will “sweep” from fmin to fmax, so that amplitude and phase are displayed as a function of frequency at the filter output. These are Bode curves, Nyquist curves, etc.

## Temporal analysis
The most commonly used types of time signals are step, impulse and ramp. This short list is not exhaustive. In fact, all kinds of time signals can be used, depending on the filter's analysis requirements.   
Of course, the response is depending of the kind of filter used and its parameters. 

### 1. Step response

The unit step signal, also called Heaviside, is defined by the following equation: $$u(t) = 0$$ if $$t$$ < $$t_0$$ else $$u(t) = 1$$

![Unit step](https://github.com/user-attachments/assets/657eedbc-3b26-4e48-a793-c204705a4e08)

Of course, it is possible to use a step with heigt different from 1. 
Generally, $$t_0$$ = 0.

### 2. Impulse response (also called pulse response)

###  3. Ramp response