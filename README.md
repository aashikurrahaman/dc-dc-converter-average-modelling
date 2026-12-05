# Average modelling of DC-DC converters: switched circuits and state-equation models in Simulink

*B.Sc. thesis, Electrical Engineering and its Automation, North China Electric Power University, Beijing · 2023*

My bachelor's thesis looked at how power converters can be described by their equations rather than by their circuits, and how feedback control holds their output at a set value. I modelled three DC-DC converters (buck, boost and buck-boost) twice in MATLAB/Simulink: once as a circuit built from switch, diode, inductor and capacitor blocks, and once as the two state equations that the circuit obeys. A PI controller and pulse-width modulation (PWM) set the output voltage, and I measured how far each output stayed from its target. The same approach then covered the other conversions: DC to AC (a single-phase H-bridge and a three-phase PWM inverter) and AC to DC (a diode bridge rectifier). This page collects the nine Simulink models and the main results.

| | |
|---|---|
| **Degree** | B.Sc. in Electrical Engineering and its Automation, North China Electric Power University (NCEPU), Beijing |
| **Supervisor** | Liu Jin (刘晋), lecturer |
| **Work** | Individual graduation thesis, submitted 30 May 2023 |
| **Software** | MATLAB/Simulink R2019a with Simscape Electrical (Specialized Power Systems library) |
| **Files** | 9 Simulink models, in [`models/`](models/) |

## In short

- **Three DC-DC converters, each in two forms.** A buck converter steps 48 V down to 24 V, a boost converter steps 24 V up to 48 V, and a buck-boost converter takes 48 V to 24 V. Each exists as a circuit model and as a model built only from its state equations, driven by the same switching signal.
- **Closed-loop control.** The buck uses two PI loops (voltage, then inductor current) and a 1 kHz PWM generator; the boost and buck-boost use one PI loop compared with a 100 Hz sawtooth.
- **Error measured as RMSE.** After the start-up transient, the root mean square error between the output and its target was 0.33 V for the buck, 1.22 V (circuit) and 0.33 V (equations) for the boost, and 1.28 V and 0.39 V for the buck-boost.
- **Inverters and a rectifier.** A square-wave H-bridge (230 V, 50 Hz), a three-phase sine-triangle PWM inverter (100 V DC link) and a single-phase diode bridge rectifier (230 V, 60 Hz), whose error falls from 26.6 V to 11.3 V as the output capacitor grows from 50 to 200 µF.

## The method

A switched converter has two states: the switch is on (S = 1) or off (S = 0). In each state the circuit is linear, so the inductor current $i_L$ and the capacitor voltage $v_o$ follow simple equations. Writing both states in one expression, with S as a variable, gives a model that Simulink can integrate directly, without any circuit blocks [1, 2]:

| Converter | Inductor current | Output voltage | Ideal duty ratio for the targets used |
|---|---|---|---|
| Buck | $L\dfrac{di_L}{dt} = S\thinspace v_s - v_o$ | $C\dfrac{dv_o}{dt} = i_L - \dfrac{v_o}{R}$ | $d = V_o/V_s = 0.5$ |
| Boost | $L\dfrac{di_L}{dt} = v_s - (1-S)\thinspace v_o$ | $C\dfrac{dv_o}{dt} = (1-S)\thinspace i_L - \dfrac{v_o}{R}$ | $d = 1 - V_s/V_o = 0.5$ |
| Buck-boost | $L\dfrac{di_L}{dt} = S\thinspace v_s - (1-S)\thinspace v_o$ | $C\dfrac{dv_o}{dt} = (1-S)\thinspace i_L - \dfrac{v_o}{R}$ | $d = V_o/(V_s + V_o) = 1/3$ |

(For the buck-boost, $v_o$ is the magnitude of the output, which is inverted.)

![Circuit model of the buck converter](images/buck_circuit.png)

*The buck converter as a circuit: a MOSFET driven by the switching signal S, a diode, the inductor, the capacitor and a 100 Ω load. Measurements of $i_L$ and $v_o$ go back to the controller.*

![Equation model of the buck converter](images/buck_switched_model.png)

*The same converter as equations: the upper chain integrates $(S\thinspace v_s - v_o)/L$ to give $i_L$, the lower chain integrates $(i_L - v_o/R)/C$ to give $v_o$. The constants are $v_s$ = 48 V, L = 0.5 H, C = 1 µF and R = 100 Ω.*

Each model is then closed with a controller that compares $v_o$ with its target and sets the switching signal S. I judged each result by the RMSE between $v_o$ and its target, computed from the time the output had settled, so that the start-up transient does not count.

## DC-DC converters

| | Buck | Boost | Buck-boost |
|---|---|---|---|
| Input → target | 48 V → 24 V | 24 V → 48 V | 48 V → 24 V |
| Inductor L | 0.5 H | 50 mH | 0.5 H |
| Capacitor C | 1 µF | 100 mF | 100 mF |
| Load R | 100 Ω | 100 Ω | 100 Ω |
| Controller | Two PI loops (Kp = Ki = 1), 10 ms low-pass filter on the duty ratio, 1 kHz PWM | One PI loop (Kp = 0.27, Ki = 0.05), saturated at 60 and compared with a 0 to 60 sawtooth at 100 Hz | Same as the boost |
| RMSE, circuit model | 0.33 V (the thesis gives one value) | 1.22 V | 1.28 V |
| RMSE, equation model | not reported | 0.33 V | 0.39 V |

The circuit models use the library's MOSFET (0.1 Ω on-resistance) and diode (0.8 V forward voltage); the equation models are ideal.

### Buck

![Buck converter controller](images/buck_control.png)

*The buck controller: the voltage error goes to a first PI regulator, whose output is the reference inductor current; the current error goes to a second PI regulator, whose output is the duty ratio. A low-pass filter smooths it before the PWM generator turns it into S.*

![Buck converter output voltage](images/buck_output.png)

*Buck output voltage: an overshoot to about 38 V at start-up, then a ripple around 24 V. RMSE from steady state: 0.33 V.*

### Boost

| Circuit model | Equation model |
|:---:|:---:|
| ![Boost converter output, circuit model](images/boost_output_circuit.png) | ![Boost converter output, equation model](images/boost_output_equations.png) |
| Rises to 48 V in about 0.7 s, without overshoot. RMSE 1.22 V | Overshoots to about 72 V, then settles at 48 V. RMSE 0.33 V |

The two models reach the same output but not the same way. The circuit model is slower and better damped; the equation model is faster but overshoots. A likely reason is that the circuit includes losses that the equations leave out, such as the MOSFET's on-resistance and the diode's forward voltage.

### Buck-boost

![Buck-boost converter controller](images/buck_boost_control.png)

*The single-loop controller used for the boost and the buck-boost: the voltage error goes to a PI regulator, a saturation block limits it, and comparing it with a sawtooth gives the switching signal S.*

| Circuit model | Equation model |
|:---:|:---:|
| ![Buck-boost converter output, circuit model](images/buck_boost_output_circuit.png) | ![Buck-boost converter output, equation model](images/buck_boost_output_equations.png) |
| RMSE 1.28 V | RMSE 0.39 V |

Both models hold the output near 24 V. The ripple follows the 100 Hz sawtooth, so a faster sawtooth would reduce it.

## Inverters (DC to AC)

**Single-phase H-bridge.** Four MOSFETs connect a 230 V DC source to a load (500 W at 230 V) with alternating polarity, switched by a 50 Hz pulse generator with no feedback. With S = 1 the load sees $+v_s$, with S = 0 it sees $-v_s$, so the equation model is a single line:

$$v_o = (2S - 1)\thinspace v_s$$

![Equation model of the H-bridge inverter](images/hbridge_switched_model.png)

*The H-bridge as an equation: $(2S - 1) \times 230$ V.*

Compared with a sine of 230 V amplitude, the square-wave output has an RMSE of 109.6 V. This is not a modelling error: it is the gap between a square wave and a sine, and it can be checked by hand. For a square wave of amplitude $V_s$ against a sine of the same amplitude,

$$\text{RMSE} = V_s\sqrt{\frac{3}{2} - \frac{4}{\pi}} \approx 0.476\thinspace V_s = 109.5 \text{ V for } V_s = 230 \text{ V}$$

which matches the simulation.

**Three-phase PWM inverter.** Six IGBTs with anti-parallel diodes feed a three-phase load through an LC low-pass filter from a 100 V DC link. Three 50 Hz sine references, shifted by 120°, are each compared with a 450 Hz triangle (nine times the output frequency); each comparison drives the upper switch of one leg, and its complement drives the lower switch, so that the two switches of a leg are never on together.

![Three-phase inverter circuit](images/inverter_3ph_circuit.png)

*The three-phase inverter: six switches, an LC filter and the load.*

| Control | Output phase voltages |
|:---:|:---:|
| ![Sine-triangle PWM control of the three-phase inverter](images/inverter_3ph_control.png) | ![Three-phase inverter output voltages](images/inverter_3ph_voltages.png) |
| Three sine references, one triangle carrier; S4, S6 and S2 are the complements of S1, S3 and S5 | Three filtered, nearly sinusoidal phase voltages at 50 Hz, 120° apart |

The thesis reports an RMSE of 0.072 V against an ideal sine.

## Rectifier (AC to DC)

![Diode bridge rectifier](images/rectifier_circuit.png)

*A single-phase diode bridge: four diodes (0.8 V forward voltage) feed a 500 Ω load with a capacitor in parallel. Source: 230 V amplitude, 60 Hz.*

![Rectifier output voltage](images/rectifier_output.png)

*Output voltage with C = 100 µF: the capacitor charges near each peak and discharges into the load between them.*

The capacitor sets the ripple, so I repeated the simulation for four values and compared the output with an ideal 230 V DC level:

| Capacitor C | 50 µF | 100 µF | 150 µF | 200 µF |
|---|---|---|---|---|
| RMSE | 26.6 V | 16.9 V | 13.7 V | 11.3 V |

The error falls steadily as the capacitor grows, but more and more slowly: doubling C from 100 to 200 µF removes a third of it.

## Looking back

These notes are my later re-reading of the thesis models, not part of the thesis.

1. **The equation models still switch.** They are driven by the same PWM signal S as the circuits, so they reproduce the ripple; they are switched state-space models. A true averaged model replaces S by the duty ratio d, a smooth value between 0 and 1, which removes the ripple and gives a model that can be linearised for controller design [3]. With S replaced by d, the equations above give the ideal duty ratios in the first table directly.
2. **The component values are for illustration.** Inductors of 0.5 H, capacitors of 100 mF (and 5 F in the inverter filter) and switching at 100 Hz to 1 kHz made the waveforms easy to see in Simulink, but practical converters of this size switch at tens or hundreds of kilohertz, with inductors in microhenries and capacitors in microfarads.
3. **One number mixes two errors.** An RMSE against a constant target adds a steady offset and the ripple together. Reporting the mean error and the peak-to-peak ripple separately would show which one the controller should fix. The same holds for the rectifier, whose output can never reach the 230 V reference, since two diodes in series drop 1.6 V.
4. **The boost controller.** The thesis's control figure for the boost repeats the buck's two-loop controller, but the saved boost model uses the single PI loop and sawtooth of the buck-boost.
5. **The three-phase error needs a re-run.** The plotted phase voltages peak at about 30 V, so the 0.072 V figure cannot be the distance from a sine of 100 V amplitude; the saved files do not record which reference it was computed against.

## Files

| File | What it is |
|---|---|
| `buck.slx` | Buck converter, circuit model, two-loop PI control and PWM |
| `buck_math.slx` | Buck converter, equation model |
| `boost.slx` | Boost converter, circuit model, single PI loop and sawtooth |
| `buck_boost.slx` | Buck-boost converter, circuit model |
| `buck_boost_math.slx` | Buck-boost converter, equation model |
| `hbridge.slx` | H-bridge inverter, circuit model. Adapted from a 2015 model whose file properties name its author as Rajarajan |
| `hbridge_math.slx` | H-bridge inverter, equation model |
| `inverter.slx` | Three-phase sine-triangle PWM inverter |
| `rectifier.slx` | Single-phase diode bridge rectifier |

The boost converter's equation model is in the thesis but not among the saved files.

```
├── README.md
├── images/   figures from the thesis, re-saved without metadata
└── models/   the 9 Simulink models, as saved in May 2023
```

## Opening the models

- MATLAB R2019a or later, with Simulink and Simscape Electrical. The circuit blocks come from its Specialized Power Systems library (formerly SimPowerSystems), so each circuit model contains a `powergui` block that sets the solver.
- Open a model and press **Run**. The scopes show the outputs plotted above; the controller gains and component values are in the block dialogs.

## References

1. S. Bacha, I. Munteanu and A. I. Bratcu, *Power Electronic Converters Modeling and Control: with Case Studies*, Springer, 2014. [doi:10.1007/978-1-4471-5478-5](https://doi.org/10.1007/978-1-4471-5478-5)
2. D. W. Hart, *Power Electronics*, McGraw-Hill, 2011.
3. R. D. Middlebrook and S. Ćuk, "A general unified approach to modelling switching-converter power stages", *IEEE Power Electronics Specialists Conference*, 1976. [doi:10.1109/PESC.1976.7072895](https://doi.org/10.1109/PESC.1976.7072895)

---

*Bachelor's thesis by Ashikur Rahaman at North China Electric Power University, Beijing, supervised by Liu Jin (刘晋). The models and figures are from the thesis; the hand check of the H-bridge error and the notes under "Looking back" were added later. The thesis document itself is not included.*
