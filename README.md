# Average modeling of DC/DC Converter

**Graduation Design (Thesis)**

Thesis title: Average modeling of DC/DC Converter  
Name: RAHAMAN ASHIKUR  
School: 国际教育学院 (School of International Education), North China Electric Power University  
Class: 电气工程 LX1902  
Supervisor: Liujin (刘晋), 讲师 (高校)  
Date: 30 May 2023

## ABSTRACT

There was a time when people only used DC sources for their applications. Then Nikola Tesla invented the first machine that works directly on AC source and developed AC generation and transmission method. From then AC in transmission started gaining demand as it is easy to transmit and can efficiently be used. But the use of DC is still ongoing. Because many of todays machines and circuits operates on DC. Each of the following method has its own merits and demerits. So, we convert one form of power to another according to our use. To convert AC to DC rectifier is used and to convert DC to AC inverter is used. We also need to change the level of voltage according to the device specifications. For that we also need to very the voltage level as well. This is where DC-DC converters (for varying DC voltage) and transformers (for varying AC voltage) come to use. This paper focuses on the control algorithm and mathematical models of these tools and output errors of each tool are also being calculated. The purpose of the research is to demonstrate, using feedback control mechanisms, how the averaged (low-frequency) behavior of a converter can be manipulated to get the desired results. There is no one control model that can specifically address this issue by itself. To this purpose, a variety of control structures, each with their own distinct way of design, which have attained a traditional status in the field of control systems theory, can be utilized with an equivalent level of efficacy. It is widely accepted as a given that pulse-width modulation is utilized in order to effect the application of the received control input to the converter switches. This article's objective is to provide a complete overview of the subject matter without covering the full scope of control methods that have been developed for the specific issue. In this chapter, the primary ideas, the design processes, and some relevant instances are discussed. The chapter concludes with two case studies and a set of issues.

**Keywords:** Converter, Power Electronics, DC, Inverter, Rectifier

## Chapter 1: Power Conversion

### 1.1. Introduction

The processing of electrical power by electronic devices that have a behavior that may be controlled falls under the purview of the field of power electronics. The utilization of power electronic (switching) converters as a means of controlling the flow of electric energy within power structures is the primary concept here. The overarching goal is to condition the output power with regard to a specific application. Obviously, the method that must be utilized to process the raw input power is established by this purpose. Its implementation gives a control structure that produces the relevant control input that effectively acts on the converter, hence altering the behavior of the converter. This is the outcome of the modification of the converter's behavior. This connection between power structures and converters has resulted in a new environment for the provision of electrical power, in which the former has grown more varied, flexible, and effective as a result of the latter. This situation has been hastened by the powerful combination of microprocessor-based control devices and high-quality switching devices, as well as by the significant development in both power handling capabilities and output power quality.

Power conversion is the process of converting electrical energy with the aid of power electronic equipment from one form to another. Power may be converted using these devices between various voltage levels, frequencies, and waveforms. The basic building blocks of power electronic systems are power semiconductor devices, such as diodes, transistors (bipolar junction transistors, MOSFETs, IGBTs), and thyristors (SCRs, GTOs). Rapid on/off switching of these devices enables precise control of the electrical power flow. Electric vehicles, renewable energy systems, industrial automation, and consumer electronics are just a few examples of the many applications that power electronics equipment and systems are employed in.

Some of the power conversion process is given by,

1. AC/DC Conversion (Rectification): During this procedure, controlled rectifiers or diodes are used to transform alternating current (AC) into direct current (DC). Power supply and rectifiers frequently employ rectifying for a variety of purposes.
2. DC/AC Conversion (Inversion): Direct current (DC) is changed into alternating current (AC) during this process. When converting DC electricity from batteries or solar panels into AC power, which is needed for many appliances and commercial purposes, inverters are employed.
3. DC/DC Conversion: DC-DC conversion involves converting DC voltage from one level to another. This is frequently necessary in situations where multiple components or subsystems demand varying voltage levels. The voltage level can be stepped up (boost), stepped down (buck), or inverted via DC-DC converters.
4. AC/AC Conversion: Changes to the voltage level, frequency, and waveform of AC electricity are made via AC-AC conversion. Different converter types, including cycloconverters, matrix converters, and voltage-source converters (VSCs), can be used to carry out this process. Applications including motor drives, voltage management, and grid interconnections frequently use AC-AC conversion.
5. AC/DC/AC Conversion (Power Control): In this procedure, AC power is converted to DC power and then back to AC power. Active power filters, uninterruptible power supplies (UPS), and adjustable-speed motor drives are a few examples of applications where it is frequently used.

Power electronic converters are capable of carrying out a wide variety of fundamental tasks. The DC voltage that is fed into DC-DC converters results in the output voltage of the converter having a different value and perhaps a different polarity from the DC voltage that is fed into the converter. DC-AC converters, also known as inverters, are electronic devices that can change a direct current (DC) voltage into an alternating current (AC) voltage that has a bipolar wave and can vary in amplitude and frequency. AC-DC converters take in an alternating current voltage and produce a unipolar voltage that contains a considerable amount of direct current as the output. In these devices, it is possible to adjust not only the waveform of the input current but also the value of the DC output voltage. It is possible for the flow of power through all of these systems to be reversed; that is, the converters may be able to function in both directions, which would include switching the functions of the input and output ports. In addition, depending on the requirements of the particular application, these converters may require the addition of electric power filtering as well as insulation between the input ground reference and the output ground reference.

Power electronic converters have a wide variety of uses, including the control of motion in electrical machines, switched-mode power supplies (SMPS), lighting drives, energy storage, distributed power generation, active power filters, flexible AC transmission systems (FACTS), conversion of renewable energy, and embedded and vehicular technology.

Controlling power converters is an integral part of every one of these systems and is ultimately accountable for the successful operation of the application as a whole. Control goals that emerge from the converter role may comprise a number of functional objectives, which can lead to a rather complex control structure. However, the converter's power efficiency and output power quality must not be negatively affected by the control structure. Because of the frequent switching and the high-frequency modulation, the converter's control mechanisms need to be able to function in the most polluted (noisy) environment possible. The inherent nonlinearities, restrictions, parameters, and load changes (the latter of which is stochastic in the majority of cases) do not make the operation of the control systems simple or straightforward. However, the most efficient operating of power converters can only ever be accomplished through control.

In this context, control of power electronic converters represents a very important issue for their proper operation, requiring special effort of analysis, selection of the most suitable set of specifications and choice of the most adequate control design method in each application case. Converters, Inverter and Rectifier are in the scope of this paper.

The various power electronic converters that are discussed here are capable of converting and controlling electrical power in an effective manner. The operation properties of pulse width modulated converters are superior to those of phase-controlled converters, yet the very process of high-frequency switching produces unwanted side effects all on its own. It would appear that phase-controlled rectifiers and ac voltage controllers will continue to play an important role in the field of power electronics for many years to come. The same observation holds true for converters that use hard switching, despite the fact that converters that use soft switching will almost surely grow their market share.

Switching functions and space vectors of voltage and current are useful tools for the analysis and management of power electronic converters because they highlight the discrete nature of these converters. It is also important to note that the progression in speed and effectiveness of information and power processing in modern PWM converters makes them practically ideal power amplifiers. This is something that should be kept in mind.

### 1.2. Modeling, Simulation and Control of Power Converters

The design of a switching converter is a nontrivial task due to multiple objectives that must be fulfilled. Cost, gauge, power efficiency, power quality and reliability of the overall structure must be considered when one is defining the objective to be optimized in the design process. Good behavior in terms of operation and energy efficiency depends on choosing the appropriate topology and component types, on sizing in terms of voltage and current handling capacities and on choosing the switching frequency. Voltage and current filters are crucial for the power quality and converter time response. Choice and design of gate drivers, including modulation (e.g., PWM) stage, galvanic insulation, etc., affect the accuracy of control input delivery. Insertion of sensors adds complexity to the power conversion structure and negatively affects its reliability.

For a given set of specifications the design engineer must perform the above-mentioned actions but also consider the presence and influence of controllers and control loops in the overall power converter operation. This usually increases the number of iterations in the design process.

To conclude, the analysis and design of power electronic converters presents significant challenges. These may be alleviated by using modeling and simulation of power electronic converters and their associated control structures, which helps the design engineer better understand converter operation. With this knowledge, the designer may anticipate if the circuit performance will meet the imposed specifications for various changes in operating conditions.

As the circuit is switched at high frequency, the amount of computing power needed to capture the circuit behavior by simulation may be important. In this respect, the type and accuracy of the circuit model are critical in simulations and in computer-aided design. An oversimplified modeling may fail to render the correct converter behavior; conversely, a complex model may lead to impractically slow simulations.

Modeling is also an important step in converter control design. Conventional control approaches always use some form of model to manipulate the low-frequency (averaged) behavior of the converter so that it complies with the set of dynamical specifications. Models used for control purposes may be different (and most often simpler) than those used for circuit design or simulation.

Control objectives are set according to the converter role in a certain application and, together with the control approach, determine the legitimacy of using one model or another. In general, good design has to do with the output power quality, which must fulfill certain standards. For example, in the case of switched-mode power supplies the control aims at feeding a DC load with constant DC voltage (in the sense that voltage variations must be contained within certain limits around the rated value) irrespective of load value. In the case of rectifiers, one may impose a double goal: to regulate the output voltage while extracting a controllable reactive power. Stand-alone inverters must output a voltage wave with constant voltage and frequency irrespective of load conditions. Power quality is addressed in the active power filters, where the control goal is high-order harmonics reduction, while the power balance between the power structure elements is maintained. In the control of renewable energy conversion systems, the balance between the produced power and the delivered power must be ensured in spite of primary resource variations. Gridconnected applications may also require one impose the delivery of a certain amount of reactive power to the power inverters or FACTS (thyristor-controlled reactors, static compensators, etc.). This list is far from exhaustive and may be continued with torque tracking in AC machine drives, load matching in induction heating, etc.

## Chapter 2: Modeling and Simulation of DC-DC Converters

### 2.1. Introduction

A DC-DC converter is an electrical device that changes the voltage level of a direct current (DC) power source to another voltage level. It is sometimes referred to as a voltage converter or voltage regulator. It is frequently utilized in a variety of situations where varying voltage levels are necessary for the efficient operation of electrical devices or circuits. Among the many uses for DC-DC converters are boosting or stepping up voltage levels (known as a step-up or boost converter), reducing voltage levels (known as a step-down or buck converter), and changing the polarity of the voltage. But the power across the whole circuit remains the same. Current adjusts accordingly thus keeps the power constant. Due to the voltage conversion of a buck converter, which lowers down the input voltage to a lower output voltage, the output current is typically higher than the input current. The load attached to an output of a buck converter determines how much current changes across it. The output current will rise if the load rises, and vice versa. The efficiency of the converter and any conversion-related losses will have an impact on the input current as well. The output current of a boost converter, which increases the input voltage to a higher output voltage, is typically lower than the input current. Once more, the load that is linked to the output determines how much current changes throughout a boost converter. The output current will rise if the load rises, and vice versa. The efficiency and losses experienced during the conversion process will also have an impact on the input current. The load and the converter's efficiency are once more what decide the change in current for a buck-boost converter, which can step up or step down the input voltage. Depending on the needed voltage conversion, the output current may be larger or lower than the input current. They are frequently utilized in portable electronic gadgets, electric cars, renewable energy systems, battery charging systems, and power supply. dc-dc converters are power electronic circuits that convert a dc voltage to a different dc voltage level, often providing a regulated output. The circuits described in this paper are classified as switchedmode dc-dc converters, also called switching power supplies or switchers. This chapter describes some basic dc-dc converter circuits.

Inductor plays the main role in a DC-DC converter. To control the flow of current through the inductor, a DC-DC converter uses switching components like transistors or MOSFETs (Metal-OxideSemiconductor Field-Effect Transistors). The converter can adjust the output voltage to the required level by periodically turning on and off the input voltage. With little power loss, switching action enables effective voltage conversion. Different topologies, including buck, boost, buck-boost, can be used to create DC-DC converters, each of which is suitable for a particular voltage conversion requirement. To enhance performance and provide features like regulation, protection, and feedback control, they may integrate extra components like capacitors, diodes, and control circuits. Overall, by providing effective voltage conversion, assuring correct power supply to various components, and facilitating the operation of devices with different voltage requirements, DC-DC converters serve a critical role in many electronic systems.

### 2.2. History

Before the advancement of power semiconductors, one of the ways to increase the voltage of a DC supply for low-power applications was to first convert it to AC by making use of a vibrator, then a step-up transformer, and lastly a rectifier. This was done in order to convert the DC voltage to AC. In situations where a greater amount of power was required, a motor–generator unit was frequently utilized. This equipment consisted of an electric motor that drove a generator that provided the requisite voltage. (The motor and generator might be two different devices, or they could be merged into a single "dynamotor" unit with no external power shaft.) These extremely inefficient and pricey designs were only used when there was no choice, such as to power a vehicle radio (which at the time employed thermionic valves (tubes) that require far higher voltages than are available from a 6 or 12 V car battery). It was only after the invention of power semiconductors and integrated circuits that it became possible to do so economically through the application of the methods detailed below. For instance, the first step is to shift the direct current (DC) power source into high-frequency alternating current (AC) so that it can be used as an input to a transformer. Because of the high frequency, the transformer can be made compact, lightweight, and inexpensive. The transformer then alters the voltage, which is then rectified so that it becomes DC. Even though transistorized power supplies were readily available by 1976, some amateur radio operators continued to use vibrator supplies and dynamotors for mobile transceivers that required high voltages. This was the case despite the fact that transistor car radio receivers did not require high voltages by that year. While it was possible to derive a lower voltage from a higher with a linear regulator or even a resistor, these methods dissipated the excess as heat; energy-efficient conversion became possible only with solid-state switch-mode circuits.

### 2.3. Uses

DC-to-DC converters are common components found in mobile electronic devices like laptop computers and mobile phones, which get the majority of their power from their respective batteries. These types of electronic devices frequently comprise a number of sub-circuits, each of which requires a voltage level that is distinct from the one that is given by the battery or an external supply (sometimes at a value that is higher or lower than the supply voltage). Additionally, the voltage of the battery will drop as its stored energy will be used up. Switched DC to DC converters provide a means to boost voltage from a partially decreased battery voltage, conserving space by not requiring the use of several batteries to achieve the same result as the switched converters The majority of DC-to-DC converter circuits additionally include a voltage regulator for the output. A few notable exceptions to this rule are high-efficiency LED power sources, which function as a type of DC-to-DC converter to control the amount of current flowing through the LEDs, as well as straightforward charge pumps that may either double or triple the output voltage. DCto-DC converters which are designed to maximize the energy harvest for photovoltaic systems and for wind turbines are called power optimizers.

For powers exceeding a few watts, the voltage converters that are used on the mains frequency range of 50–60 Hz need to be huge and heavy transformers. Because of this, they are expensive, and in addition, there is a risk of energy loss due to eddy currents that occur within their cores and windings. Techniques that convert DC to DC power employ transformers or inductors and can operate at considerably higher frequencies. These techniques also require components that are more smaller, lighter, and more affordably priced. As a consequence of this, these methods are utilized even in situations where a mains transformer may be used; for instance, when it comes to domestic electronic equipment, it is preferred to rectify mains voltage to DC, use switch-mode techniques to convert it to high-frequency AC at the required voltage, and then, typically, rectify to DC. This is because the mains transformer would convert the DC to an AC current at a different voltage. The complete complex circuit is less expensive and uses less energy than a more straightforward mains transformer circuit that produces the same output. In the context of microgrids operating at varying voltages, DC-to-DC converters are a common piece of equipment for use in these systems.

### 2.4. Electronic Conversion

Electronic converters which are practical make use of switching mechanisms. Switched-mode DCto-DC converters take the energy from the input, temporarily store it, and then release it to the output at a different voltage. This allows the converter to change the level of the DC voltage from one level to another, which might be higher or lower. The storage may take place in electric field storage components (capacitors) or magnetic field storage components (inductors, transformers). This method of conversion has the ability to either raise or lower the voltage. Switching conversion is typically more power-efficient than linear voltage regulation, which wastes power by releasing it as heat and has an efficiency range that typically falls between 75% and 98%. The rise and fall periods of semiconductor devices need to be extremely quick in order to maximize efficiency. However, when combined with the layout parasitic effects, these extremely fast transitions make circuit design extremely difficult. Because of its better efficiency, a switched-mode converter requires less heatsinking, which in turn helps portable equipment's batteries last longer before needing to be replaced. Because power FETs are able to switch more efficiently and with lower switching losses at higher frequencies than power bipolar transistors, efficiency has increased since the late 1980s thanks to their employment. Power FETs also require less complex drive circuitry than power bipolar transistors do. Another significant advancement in DC-DC converters is the elimination of the flyback diode in favor of synchronous rectification through the use of a power FET. This type of rectification has a significantly lower "on resistance," which results in a reduction in switching losses. An electro-mechanical vibrator was used in low-power DC-to-DC synchronous converters before the widespread availability of power semiconductors. This was followed by a voltage step-up transformer that fed a vacuum tube or semiconductor rectifier, or synchronous rectifier contact on the vibrator.

The vast majority of DC-to-DC converters are only capable of moving power in one direction, and that is from the specific input to the output. However, by replacing all of the diodes in the switching regulator with individually regulated active rectification, the topologies of all switching regulators may be transformed into bidirectional designs that are able to move power in either direction. A bidirectional converter is useful in applications that need regenerative braking of cars, for instance. In this type of braking, power is supplied to the wheels while the vehicle is in motion, but the wheels themselves supply the power when the vehicle is slowing down.

Switching converters are electronically complicated, despite the fact that they only require a small number of components. To achieve steady operation and to maintain switching noise (EMI or RFI) at acceptable levels, the components of these high-frequency circuits, like the components of any other highfrequency circuit, need to be carefully designed and physically organized. In applications that require voltage-dropping, their cost is higher than that of linear regulators; nonetheless, their cost has been lowering as a result of developments in chip design.

Integrated circuits (ICs) are one form of DC-to-DC converter, and they require only a small number of extra components. In addition, converters can be purchased as fully functional hybrid circuit modules, which are prepared for integration into an existing electronic assembly.

Although linear regulators could be described precisely as DC-to-DC converters, this usage is not typical. Linear regulators are used to output a stable DC that is independent of the input voltage and output load from a higher but less stable input. This is accomplished by dissipating surplus volt-amperes as heat. (One might say the same thing about a straightforward voltage dropper resistor, whether or whether it is stabilized by a voltage regulator or Zener diode that comes after it.)

Additionally, there are basic capacitive voltage doubler circuits and Dickson multiplier circuits. These circuits use diodes and capacitors to double a DC voltage by an integer value. However, these circuits often only generate a tiny current.

### 2.5. Terminology

**Step-down**  
A type of voltage converter with an output voltage that is lower than the input voltage (also known as a "buck" converter).

**Step-up**  
A type of voltage converter that has an output voltage that is greater than the input voltage (also known as a boost converter).

**Continuous current mode**  
Within the inductive energy storage, the current and, thus, the magnetic field cannot be allowed to decrease to zero.

**Discontinuous current mode**  
There is a possibility that the current, and consequently the magnetic field, in the inductive energy storage will reach or cross zero.

**Noise**  
Electrical and electromagnetic signal noise that isn't wanted, often consisting of switching artifacts.

**RF noise**  
Switching converters are known to emit radio waves at the switching frequency as well as the switching frequency's harmonics. Switching converters like the split-pi, forward converter, or Cuk converter that operate in continuous current mode produce less harmonic noise than other switching converters. This is because these switching converters generate triangular switching current. Other switching converters. RF noise creates electromagnetic interference (EMI). Acceptable levels are contingent on the circumstances; for instance, being in close proximity to RF circuitry necessitates greater suppression than merely meeting rules.

**Coil-integrated DC/DC converters**  
These might comprise an integrated circuit for power control, a coil, a capacitor, and a resistor; having fewer components in a single integrated solution helps reduce the amount of mounting space required.

**Input noise**  
There is a possibility of detectable noise in the input voltage. In addition to this, if the converter loads the input with acute load edges, it has the potential to produce RF noise from the power lines that it is receiving. In the input stage of the converter, there should be appropriate filtering to prevent this from happening.

**Output noise**  
The output of a perfect DC-to-DC converter would be a voltage that is both stable and unchanging. However, true converters will always create a DC output that will have some level of electrical noise superimposed on top of it. The switching frequency & its harmonics are both affected by the switching noise that is produced by switching converters. In addition, there is some amount of thermal noise present in all electrical circuits. Certain radiofrequency and analog circuits are extremely sensitive, thus they require a power supply that has an extremely low level of noise, which can only be delivered by a linear regulator. Some analog circuits that need a power supply with relatively low noise can handle some of the less-noisy switching converters, such as those that use continuous triangular waveforms instead of square waves. These circuits require a relatively low level of background noise.

### 2.6. Buck Converter

#### 2.6.1. Introduction

In a DC-DC converter known as a buck converter, the input voltage is stepped down or reduced to a lower output voltage level. To effectively transmit power to parts or devices that need a lower voltage, it is frequently employed in electronic systems and power supplies. A few essential parts are required for the fundamental operation of a buck converter: an inductor, a switch (usually a transistor), a diode, and a capacitor. Current passes through the inductor when the switch is closed, storing energy in its magnetic field. The output voltage rises as a result. The output voltage is decreased when the switch is opened because the inductor's energy is released, and the diode permits current to pass to the output capacitor.

It is taken for granted that this is the idealized scenario. When it comes to this particular aspect, the conceptual model of a buck converter can be understood most well in terms of the relationship between the current and the voltage produced by the inductor. When the switch is in the open position (the off state), there is no current flowing through the circuit. When the switch is first closed (in the on-state), the current will start to increase, and the inductor will generate a voltage across its terminals that is opposite to the changing current in reaction to the switch being in this condition. This voltage drop reduces the net voltage that is present across the load because it works as a counterbalance to the voltage that is present at the source. After some period of time, the rate of change of current will begin to slow down, which will result in a drop in the voltage across the inductor and an increase in the voltage at the load. The inductor will be storing energy in the form of a magnetic field during this time period.

If the switch opens while the current continues to change, then there will constantly be a voltage drop across the inductor. Because of this, the net voltage at the point of load will always be lower than the voltage source that was being input. When the switch is turned back off, the voltage source will be disconnected from the circuit, which will result in a reduction in the amount of current flowing through it. The falling current will cause a voltage drop across the inductor, which is the opposite of the drop that occurs when the inductor is in the on state. This transforms the inductor into a current source. The flow of current through the load is maintained by the energy that is stored in the magnetic field of the inductor. When added to the current that is flowing during the on-state, this current, which is flowing while the input voltage source disconnects, results in a total current that is more than the average input current (which is zero when the device is in the off-state).

The "increase" in average current compensates for the decrease in voltage and, ideally, maintains the same amount of power that was originally supplied to the load. When the inductor is in its off state, the energy that it has been storing is being released into the remainder of the circuit. In the event that the switch is closed once more before the inductor has completely discharged (in the on-state), the voltage that is present at the load is always greater than zero.

#### 2.6.2. Input and Output Voltage Relationship

If the low-pass filter is ideal, the output voltage is the average of the input voltage to the filter. The input to the filter, Vx in Figure 1, is Vs when the switch is closed and is zero when the switch is open, provided that the inductor current remains positive, keeping the diode on. If the switch is closed periodically at a duty ratio D, the average voltage at the filter input is VsD.

This analysis assumes that the diode remains forward biased for the entire time when the switch is open, implying that the inductor current remains positive. An inductor current that remains positive throughout the switching period is known as continuous current. Conversely, discontinuous current is characterized by the inductor current’s returning to zero during each period.

The key to the analysis for determining the output Vo is to examine the inductor current and inductor voltage first for the switch closed and then for the switch open. The net change in inductor current over one period must be zero for steady state operation. The average inductor voltage is zero.

**Analysis for the Switch Closed** When the switch is closed in the buck converter circuit, the diode is reverse-biased. The voltage across the inductor is,

$$v_L = v_s - v_o = L\frac{di_L}{dt}$$

Rearranging,

$$\frac{di_L}{dt} = \frac{v_s - v_o}{L}$$

Since the derivative of the current is a positive constant, the current increases linearly. The change in current while the switch is closed is computed by modifying the preceding equation.

$$\frac{di_L}{dt} = \frac{\Delta i_L}{\Delta t} = \frac{\Delta i_L}{DT} = \frac{v_s - v_o}{L}$$

$$\Delta i_{L(Closed)} = \left(\frac{v_s - v_o}{L}\right)DT$$

**Analysis for the Switch Open** When the switch is open, the diode becomes forward biased to carry the inductor current. The voltage across the inductor when the switch is open is,

$$v_L = -v_o = L\frac{di}{dt}$$

Rearranging,

$$\frac{di_L}{dt} = -\frac{v_o}{L}$$

The derivative of current in the inductor is a negative constant, and the current decreases linearly as shown in Fig. 6-4b. The change in inductor current when the switch is open is,

$$\frac{\Delta i_L}{\Delta t} = \frac{\Delta i_L}{(1-D)T} = -\frac{v_o}{L}$$

$$i_{L(open)} = -\left(\frac{v_o}{L}\right)(1-D)T$$

Steady-state operation requires that the inductor current at the end of the switching cycle be the same as that at the beginning, meaning that the net change in inductor current over one period is zero. This requires,

$$\Delta i_{L(Closed)} + i_{L(open)} = 0$$

$$\left(\frac{v_s - v_o}{L}\right)DT - \left(\frac{v_o}{L}\right)(1-D)T = 0$$

Solving for $v_o$,

$$v_o = v_s D$$

The buck converter produces an output voltage that is less than or equal to the input.

#### 2.6.3. Output Voltage Ripple

The phenomenon known as "output voltage ripple" is given its name because it causes the output voltage to increase during the On-state and then decrease when it is in the Off-state. This is caused by a combination of a number of elements, some of which include, but are not limited to, switching frequency, output capacitance, inductor, load, and any current-limiting characteristics that the control circuitry may have.

If we shift the output current versus time waveform (continuous mode) down so that the average output current is along the time axis, we can get the closest approximation to the ripple voltage of the output signal. By doing this, we are able to observe the waveform of the alternating current going into and out of the output capacitor(sawtooth waveform). We note that Vc-min (where Vc is the capacitor voltage) occurs at ton/2 (just after capacitor has discharged) and Vc-max at toff/2. By integrating Idt (= dQ ; as I = dQ/dt, C = Q/V so dV = dQ/C) under the output current waveform through writing output ripple voltage as dV = Idt/C we integrate the area above the axis to get the peak-to-peak ripple voltage as: ΔV = ΔI T/8C (where ΔI is the peak-to-peak ripple current and T is the time period of ripple. A full explanation is given there.) We note from basic AC circuit theory that our ripple voltage should be roughly sinusoidal: capacitor impedance times ripple current peak-to-peak value, or ΔV = ΔI / (2ωC) where ω = 2πf, f is the ripple frequency, and f = 1/T, T the ripple period. This gives: ΔV = ΔI T/2πC), and we compare to this value to confirm the above in that we have a factor of 8 vs a factor of ~ 6.3 from basic AC circuit theory for a sinusoid. This gives confidence in our assessment here of ripple voltage. The paragraph directly below pertains that directly above and may be incorrect.

The current that is being referred to in this equation represents the load current when the Off state is being utilized. In the On state, the current is equal to the difference between the current flowing through the switch (also known as the source current) and the current flowing through the load. The duty cycle and the switching frequency work together to determine the duration of time, denoted by the notation dT.

A rough rule of thumb is that the amount of the ripple will decrease if the output capacitance or switching frequency is increased. The amount of ripple that occurs at the output voltage is often a design parameter for the power supply and is chosen depending on a number of different criteria. The selection of a capacitor is typically governed by factors like cost, physical size, and the non-idealities of a number of different capacitor types. The selection of the switching frequency is often dictated by the needs for efficiency, which have a tendency to decline at higher operating frequencies, as will be detailed further below in the section titled Effects of non-ideality on the efficiency. Concerns about EMI can also be raised by switching at a higher frequency.

One of the drawbacks of using a switching power supply is that the output voltage might fluctuate, which can also be used as a quality indicator of the supply.

#### 2.6.4. Mathematical Model and Control Algorithm

The ability to gauge the output voltage is one of the fundamental prerequisites for direct output control. In addition to this, it is presumed that the criterion of a minor ripple has been met. Controlling the output voltage is accomplished through the utilization of the straightforward yet exceptionally effective concept of negative feedback, which is founded on the converter averaged linear model. This allows the system loop to be closed, and it also provides a mechanism to conveniently adjust the system's static and dynamic properties. Figure 1 shows the schematic diagram of Buck Converter built in MATLAB Simulink. 48V source, Vs, has been used as input voltage. And the goal is to get 24V as output using frequent turn on and off the MOSFET. MOSFET is on when S=1, and it is off when S=0.

Let, S=1, the input voltage of the buck converter is applied across the inductor when the switch is closed (turned on). The current flowing through the inductor therefore starts to ramp up from its original value. The diode connected in parallel with the load is also reverse-biased and not conducting at the same time.

$$v_L = v_s - v_o$$

$$\frac{di_L}{dt} = \frac{v_s - v_o}{L}$$

Let, S=0, The buck converter's switch opens (turns off) after a set amount of time. Due of the inductor's ability to resist fluctuations in current, the current through it now wants to continue flowing. But because the switch is open, the current must find another route to move forward.

Therefore,

$$v_L = -v_o$$

$$\frac{di_L}{dt} = -\frac{v_o}{L}$$

$$\frac{di_L}{dt} = \frac{Sv_s - v_o}{L} \qquad (1)$$

And,

$$i_C = i_S - i_o$$

$$\frac{dv_o}{dt} = \frac{i_L - \frac{v_o}{R}}{C} \qquad (2)$$

The control algorithm and mathematical model of Buck converter is derived from equation (1) and (2), which follows the figure 2. Here the inductor current and output voltage are state variables and following the given equations the mathematical model is formed. In the mathematical model we can see that the model can be divided into two sections. On the upper section the inductor current, iL, using the constants i.e., source voltage, switch state, and inductance, is determined. On the lower section, iL, Vo and R is used to determine output voltage, Vo. Here a question arises that how we can determine Vo using input Vo. The Vo is given an initial value and by iteration the final Vo is defined.

![Figure 1. Buck Converter Schematic.](images/fig01_buck_schematic.png)

*Figure 1. Buck Converter Schematic.*

![Figure 2. Mathematical Model of Buck Converter](images/fig02_buck_math_model.png)

*Figure 2. Mathematical Model of Buck Converter*

The output voltage error is derived using reference and measured values in the control algorithm. The PI regulator receives the error, and the output of the regulator outputs the reference inductor current. This value, along with the measured inductor current value, is used to calculate current error, which is then applied to the PI regulator to determine duty cycle. To reduce variance, a low-pass filter is applied to the duty cycle signal. The DC-PWM generator receives the duty cycle at the end of the algorithm to produce PWM signals. Output voltage and inductor current are the mathematical model's outputs. The converter is controlled by PWM signals that have an S function. S changes the output voltage and inductor current.

![Figure 3. Control algorithm of Buck Converter.](images/fig03_buck_control.png)

*Figure 3. Control algorithm of Buck Converter.*

Now, for the output voltage, we can see that the voltage goes up and keeps oscillating around 24V (figure 3). Note that the input voltage level was 48V. and it decreased to 24 volts as we desired. Now we will compare it with constant 24 value (ideal case) and determine the root mean square error (RMSE). RMSE of the output voltage is 0.3301V. The following RMSE does not include the initial oscillation, but it is measured from the steady state time. As the initial oscillations will affect almost zero in a very large amount of time. As a means of a large scale of time before steady state is negligible.

![Figure 4. Output voltage vs time.](images/fig04_buck_output.png)

*Figure 4. Output voltage vs time.*

#### 2.6.5. Efficiency

Conduction losses and switching losses are the two most significant phenomena that can have an effect on efficiency.

Losses in conduction occur whenever there is a current running through the components, and as a result, they are dependent on the load. They are brought about by the Joule effect, which occurs in the resistance of the conducting transistor or MOSFET switch, as well as in the winding resistance of the inductor, and the equivalent series resistance of the capacitor. In this scenario, the percentage of losses to current equals the square of the current. Conduction losses are formed as a result of the diode forward voltage drop, which is typically 0.7 V or 0.4 V for a schottky diode. These losses are proportional to the current in this scenario.

Switching losses can occur in both the transistor and the diode whenever there is an overlap of the voltage and the current during the transitions between the closed and open states. It is possible to minimize the switching losses that are brought on by the reverse recovery of a conventional PN diode by employing a schottky diode. The switching frequency has a proportional relationship with the switching losses.

There is also a command circuit present in a full-fledged real-world buck converter, and its purpose is to adjust either the output voltage or the inductor current. Both of these components, the circuit and the MOSFET gate controller, have a power consumption, which lowers the converter's overall efficiency.

### 2.7. Boost Converter

#### 2.7.1. Introduction

A boost converter is a kind of DC-DC converter that boosts or enhances the input voltage to raise the output voltage. It is frequently employed in situations when a greater voltage than the available input voltage is needed, such as in LED lighting, battery-powered systems, and renewable energy systems. Key parts of a boost converter, including an inductor, a switch (often a transistor), a diode, and a capacitor, are required for its fundamental operation. Current passes through the inductor when the switch is closed, storing energy in its magnetic field. The output voltage rises as a result. The diode permits current to flow to the output capacitor when the switch is opened, maintaining the higher output voltage. The energy held in the inductor is released when the switch is closed.

#### 2.7.2. History

In order to achieve a high level of efficiency, the switch on the switched-mode power supply (SMPS) must have a rapid on/off cycle and a low level of loss. The introduction of a commercial semiconductor switch in the 1950s constituted a significant turning point that paved the way for the development of SMPSs such as the boost converter. When semiconductor switches first became commercially available in the early 1960s, considerable advancements were made in the development of DC-to-DC converters. The rapid development of the converter was spurred on by the demand for compact, lightweight, and energy-efficient power converters within the aircraft sector.

Because their models are dependent on whether a switch is open or closed, switched systems such as SMPS are difficult to design. 1977 saw the publication of R. D. Middlebrook of Caltech's models for the DC to DC converters that are still in use today. Using a method known as state-space averaging, Middlebrook created an average of the many circuit designs for each state of the switch. The consolidation of these two different systems into one saved time and effort. Insightful design equations were generated as a result of the new model, which aided in the expansion of SMPS.

#### 2.7.3. Application

**Battery power systems**

In order to obtain a higher voltage, battery power systems frequently stack individual cells in series. However, due to the lack of available area, sufficient stacking of cells is not achievable in many applications that require high voltage. Boost converters have the ability to raise the voltage while simultaneously decreasing the number of cells. In addition to lighting systems and hybrid electric vehicles (HEV), hybrid electric vehicles (HEV) are another application that utilizes boost converters.

The hybrid electric Toyota Prius model NHW20 uses a motor that operates at 500 volts. If there wasn't a boost converter, the Prius's motor would need to be powered by over 417 individual cells. The battery voltage in a Prius is increased from 202 V to 500 V, despite the fact that the Prius only utilizes 168 cells (citation needed). Boost converters are also used to provide power to devices in applications on a smaller scale, such as portable lighting systems. In order to produce light, a white LED normally needs 3.3 V, and a boost converter may increase the voltage coming from a single 1.5 V alkaline cell to provide sufficient power for the lamp.

**Joule thief**

The 'Joule thief' circuit, which is based on blocking oscillator ideas, makes use of an unregulated boost converter as the mechanism for increasing voltage. This circuit topology is used with low power battery applications and is aimed at the ability of a boost converter to ‘steal' the remaining energy in a battery. It is utilized with applications that require a boost converter. This energy would be lost if it were not for the fact that the low voltage of a battery that is almost completely depleted renders it unsuitable for a typical load. This energy would otherwise go to waste since many applications do not permit sufficient current to pass through a load when the voltage drops below a certain threshold. This drop in voltage is a hallmark of the ever-present alkaline battery and takes place as the battery's capacity decreases over time. Because the equation for power is $P = \frac{V^2}{R}$ and R tends to remain constant, the amount of power that is available to be used by the load reduces dramatically if the voltage in the system is lowered.

**Photovoltaic cells**

Solar photovoltaic (PV) systems make use of a specialized variety of boost converters known as voltage-lift type boost converters. These power converters improve the power quality and raise the performance of entire PV systems by adding the passive components of a standard boost-converter, which are a diode, an inductor, and a capacitor.

#### 2.7.4. Input and Output Voltage Relationship

**Analysis for the Switch Closed** When the switch is closed, the diode is reversebiased. Kirchhoff’s voltage law around the path containing the source, inductor, and closed switch is,

$$v_L = v_s = L\frac{di_L}{dt}$$

Or,

$$\frac{di_L}{dt} = \frac{v_s}{L}$$

The rate of change of current is a constant, so the current increases linearly while the switch is closed, as shown in Fig. 6-9b. The change in inductor current is computed from,

$$\frac{\Delta i_L}{\Delta t} = \frac{\Delta i_L}{DT} = \frac{v_s}{L}$$

Solving for $\Delta i_L$ for the switch closed,

$$\Delta i_{L(closed)} = \frac{v_S DT}{L}$$

**Analysis for the Switch Open** When the switch is opened, the inductor current cannot change instantaneously, so the diode becomes forward-biased to provide a path for inductor current. Assuming that the output voltage Vo is a constant, the voltage across the inductor is,

$$v_L = v_s - v_o = L\frac{di_L}{dt}$$

$$\frac{di_L}{dt} = \frac{v_s - v_o}{L}$$

The rate of change of inductor current is a constant, so the current must change linearly while the switch is open. The change in inductor current while the switch is open is,

$$\frac{\Delta i_L}{\Delta t} = \frac{\Delta i_L}{(1-D)T} = \frac{v_s - v_o}{L}$$

Solving for $\Delta i_L$,

$$\Delta i_{L(open)} = \frac{(v_s - v_o)(1-D)T}{L}$$

For steady-state operation, the net change in inductor current must be zero. Using Eqs. (6-25) and (626),

$$\Delta i_{L(closed)} + \Delta i_{L(open)} = 0$$

$$\frac{v_S DT}{L} + \frac{(v_s - v_o)(1-D)T}{L} = 0$$

Solving for $v_o$,

$$v_o = \frac{v_s}{1-D}$$

It shows that if the switch is always open and D is zero, the output voltage is the same as the input. As the duty ratio is increased, the denominator of it becomes smaller, resulting in a larger output voltage. The boost converter produces an output voltage that is greater than or equal to the input voltage. However, the output voltage cannot be less than the input, as was the case with the buck converter.

#### 2.7.5. Mathematical Model and Control Algorithm

Figure 5 shows the schematic diagram of Boost Converter built in MATLAB Simulink. A 24V source, Vs, has been used as input voltage. And the goal is to get 48V as output using frequently turn on and off the MOSFET. MOSFET is on when S=1, and it is off when S=0.

Let, S=1, The input voltage is applied across the inductor when the boost converter's switch is closed (turned on). The current flowing through the inductor as a result begins to ramp up from its original value. Due to reverse bias, the diode connected in parallel with the output is non-conducting.

$$v_L = v_s \qquad \frac{di_L}{dt} = \frac{v_s}{L}$$

And,

$$i_C = -\frac{v_o}{R}$$

$$\frac{dv_o}{dt} = -\frac{v_o}{RC}$$

Let, S=0, The boost converter's switch opens (turns off) after a set amount of time. Due of the inductor's ability to resist fluctuations in current, the current through it now wants to continue flowing. But because the switch is open, the current must find another route to move forward.

$$v_L = v_s - v_o$$

$$\frac{di_L}{dt} = \frac{v_s - v_o}{L}$$

And,

$$i_C = i_L - \frac{v_o}{R}$$

$$\frac{dv_o}{dt} = \frac{i_L}{C} - \frac{v_o}{RC}$$

Therefore,

$$\frac{di_L}{dt} = \frac{v_s - v_o(1-S)}{L} \qquad (3)$$

$$\frac{dv_o}{dt} = \frac{i_L(1-S)}{C} - \frac{v_o}{RC} \qquad (4)$$

The mathematical model of Buck converter is derived from equation (3) and (4), which follows figure 6. The upper part of the mathematical model determines inductor current and lower part of the model determined the voltage output. The switch state is determined by the control algorithm same as buck converter.

![Figure 5. Boost Converter Electrical Schematic.](images/fig05_boost_schematic.png)

*Figure 5. Boost Converter Electrical Schematic.*

![Figure 6. Mathematical Model of Boost Converter.](images/fig06_boost_math_model.png)

*Figure 6. Mathematical Model of Boost Converter.*

![Figure 7. Control algorithm.](images/fig07_boost_control.png)

*Figure 7. Control algorithm.*

Output voltages against time gives different results for electric and mathematic model for boost converter. Both are pretty accurate results and gives RMSE values of 1.2153V and 0.33192V respectively after settling time. Before settling time there is much error which is not considered here as larger period the time before settling will be quite negligible.

| (a) | (b) |
|---|---|
| ![Figure 8 (a)](images/fig08a_boost_circuit_result.png) | ![Figure 8 (b)](images/fig08b_boost_math_result.png) |

*Figure 8. Simulation result of (a) Electrical Circuit, (b) Mathematical Model*

Mathematical model is ideal characteristics of this converter. In electrical simulation a lot more parameters add up besides their ideal behavior. In figure 8, we can see in electrical simulation the signal took longer time to reach steady state but in mathematical model it got there earlier but yet suffering from overshooting.

### 2.8. Buck-Boost Converter

#### 2.8.1. Introduction

A DC-DC converter known as a "buck-boost" can either step up or step down the input voltage to achieve the desired output voltage level. It is a flexible converter that can operate in the buck mode to reduce voltage and the boost mode to increase voltage. The buck-boost converter is frequently employed in situations where a positive or negative voltage output is required or where the input voltage is unpredictable. An inductor, a switch (usually a transistor), a diode, and a capacitor are all used in a buckboost converter's fundamental operation. The switch regulates the connection between the inductor and the input voltage source. When the switch is closed in the buck mode, current passes through the inductor, which stores energy in its magnetic field. The result is a lower output voltage than input voltage. When the switch is open in boost mode, the inductor's energy is released, the diode permits current to flow to the output capacitor, and the consequence is an output voltage that is higher than the input voltage.

In conclusion, a buck-boost converter is a type of DC-DC converter that enables operations in both the buck mode, which lowers voltage, and the boost mode, which raises voltage. To produce the desired output voltage level, it can step up or step down the input voltage. The buck-boost converter is frequently employed in situations where both positive and negative voltage outputs are required or where the input voltage is changeable.

#### 2.8.2. Input and Output Voltage Relationship

Another basic switched-mode converter is the buck-boost converter shown in Figure 9. The output voltage of the buck-boost converter can be either higher or lower than the input voltage.

**Analysis for the Switch Closed** When the switch is closed, the voltage across the inductor is,

$$v_L = v_s = L\frac{di_L}{dt}$$

$$\frac{di_L}{dt} = \frac{v_s}{L}$$

The rate of change of inductor current is a constant, indicating a linearly increasing inductor current. The preceding equation can be expressed as,

$$\frac{\Delta i_L}{\Delta t} = \frac{\Delta i_L}{DT} = \frac{v_s}{L}$$

Solving for $\Delta i_L$ when the switch is closed gives,

$$\Delta i_{L(closed)} = \frac{v_s DT}{L}$$

**Analysis for the Switch Open** When the switch is open, the current in the inductor cannot change instantaneously, resulting in a forward-biased diode and current into the resistor and capacitor. In this condition, the voltage across the inductor is,

$$v_L = v_o = L\frac{di_L}{dt}$$

$$\frac{di_L}{dt} = \frac{v_o}{L}$$

Again, the rate of change of inductor current is constant, and the change in current is,

$$\frac{\Delta i_L}{\Delta t} = \frac{\Delta i_L}{(1-D)T} = \frac{v_o}{L}$$

Solving for $\Delta i_L$,

$$\Delta i_{L(open)} = \frac{v_o(1-D)T}{L}$$

For steady-state operation, the net change in inductor current must be zero over one period.

$$\Delta i_{L(closed)} + \Delta i_{L(open)} = 0$$

$$\frac{v_s DT}{L} + \frac{v_o(1-D)T}{L} = 0$$

Solving for $v_o$,

$$v_o = -v_s\left(\frac{D}{1-D}\right)$$

It shows that the output voltage has opposite polarity from the source voltage. Output voltage magnitude of the buck-boost converter can be less than that of the source or greater than the source, depending on the duty ratio of the witch. If D = 0.5, the output voltage is larger than the input; and if D = 0.5, the output is smaller than the input. Therefore, this circuit combines the capabilities of the buck and boost converters. Polarity reversal on the output may be a disadvantage in some applications, however.

#### 2.8.3. Mathematical Model and Control Algorithm

When, S=1, The input voltage of the buck-boost converter is applied across the inductor when the switch is closed (turned on). From its starting value, the current through the inductor starts to ramp up. Due to reverse bias, the diode connected in parallel with the output is non-conducting.

$$v_L = v_s$$

$$\frac{di_L}{dt} = \frac{v_s}{L}$$

And,

$$i_C = -\frac{v_o}{R}$$

$$\frac{dv_o}{dt} = \frac{v_o}{RC}$$

When, S=0, The switch in the buck-boost converter is opened (turned off) after a certain amount of time. Due of the inductor's ability to resist fluctuations in current, the current through it now wants to continue flowing. But because the switch is open, the current must find another route to move forward.

$$v_L = -v_o$$

$$\frac{di_L}{dt} = -\frac{v_o}{L}$$

And,

$$i_C = i_L - i_o$$

$$\frac{dv_o}{dt} = \frac{i_L}{C} - \frac{v_o}{RC}$$

Therefore,

$$\frac{di_L}{dt} = \frac{Sv_i - (1-S)v_o}{L} \qquad (5)$$

$$\frac{dv_o}{dt} = \frac{(1-S)i_L}{C} - \frac{v_o}{RC} \qquad (6)$$

The schematic is shown in figure 9, and the mathematical model for the converter is derived by equation (5) and (6) is shown in figure 10.

![Figure 9. Buck-Boost Converter Schematic.](images/fig09_buck_boost_schematic.png)

*Figure 9. Buck-Boost Converter Schematic.*

![Figure 10. Mathematical Model of Buck-Boost Converter.](images/fig10_buck_boost_math_model.png)

*Figure 10. Mathematical Model of Buck-Boost Converter.*

The control algorithm for the Buck-Boost is different. But works in a more straight-forward way. Firstly, the output voltage is compared with the reference voltage. So, the output is the error in voltage. The PI regulator receives the error, and its output is the predictions of inductor current. Then a saturation block is used to prevent any unwanted spikes. The result is then compared with a high frequency square tooth signal thus it creates PWM signal which later can be fed to MOSFETs gate. If the voltage is less than reference the PWM duty cycle becomes short, otherwise the PWMs duty cycle is bigger stabilizing the converters output voltage to required level. (More info: Appendix A)

![Figure 11. Control Algorithm of Buck-Boost Converter.](images/fig11_buck_boost_control.png)

*Figure 11. Control Algorithm of Buck-Boost Converter.*

From the output voltage vs time plot we can see that; the required voltage is successfully acquired. It goes up to 24 V and keeps oscillating around it. The oscillation rate can be controlled by controlling frequency of the saw tooth signal generator in control algorithm. Using sawtooth frequency of 100Hz, we can find root mean square error of 1.2819V for electrical simulation and 0.38569V for mathematical model.

| (a) | (b) |
|---|---|
| ![Figure 12 (a)](images/fig12a_buck_boost_circuit_result.png) | ![Figure 12 (b)](images/fig12b_buck_boost_math_result.png) |

*Figure 12. Simulation result of (a) Electrical Circuit, (b) Mathematical Model*

### 2.9. Summery

- A switched-mode dc-dc converter is much more efficient than a linear converter because of reduced losses in the electronic switch.
- A buck converter has an output voltage less than the input.
- A boost converter has an output voltage greater than the input.
- Buck-boost and Cuk converters can have output voltages greater than or less than the input, but there is a polarity reversal.
- A SEPIC (single-ended primary-inductor converter) can have an output voltage greater than or less than the input with no polarity reversal.
- Output voltage is generally reduced from the theoretical value when switch drops and inductor resistances are included in the analysis.
- Capacitor equivalent series resistance (ESR) may produce an output voltage ripple much greater than that of the capacitance alone.
- Interleaved converters have parallel switch/inductor paths to reduce the current variation in the output capacitor.
- Discontinuous-current modes for dc-dc converters are possible and sometimes desirable, but inputoutput relationships are different from those for the continuous-current modes.
- Switched-capacitor converters charge capacitors in one configuration and then use switches to reconnect the capacitors to produce an output voltage different from the input.
- PSpice can be used to simulate dc-dc converters by using a voltage-controlled switch or by using an averaged circuit model.

## Chapter 3. Modeling and Simulation of Inverter

### 3.1. Introduction

The sector can be started with an easy example. People’s house apparatus works on AC source. But energy stored in a battery (which is most used) generates DC voltage. Which is unable to power a house’s electrical devices. So keeping in mind of the problem we can simply say if we can convert the DC source into AC source we can make a solution to the situation. Direct current (DC) power is transformed into alternating current (AC) power by an inverter, a power electrical device. Basically, it completes the DC/AC conversion process. Electric vehicles, uninterruptible power supplies (UPS), renewable energy systems, and residential and commercial power systems are just a few of the applications where inverters are utilized extensively.

Insulated gate bipolar transistors (IGBTs), MOSFETs and soon which function as electronic switches to control the flow of current, are a common component of inverters. A control circuit regulates the switching pattern for these switches based on the input DC voltage, the desired AC output voltage, and other factors. The basic working function of inverter is that it periodically turns on and off its switches to control its current flow to the load. For half cycle the load gets current from a single direction and on the other half cycle, the load gets current from the opposite direction. This property goes for the square wave inverter. PWM inverters are better in use as it can give more better results than a square wave inverter. In a PWM inverter the output duty cycle is controlled by creating a virtual sinusoidal signal. The more amplitude the signal gives, the more duty-cycle the PWM inverter will create. Thus, by using a simple low pass filter at the end we can remove all the other higher frequencies from the output except the reference frequency. The steps are follows:

1. Rectification (optional): A rectifier may be used to convert AC energy into DC if the energy source at the input is AC (such as electricity from the grid). Applications that must first convert AC electricity to DC before converting it back to AC must do this. This step is not required, though, for systems that accept DC input (from a battery or solar panel, for example).
2. Energy Storage: A DC link, which commonly consists of a capacitor or other energy storage component, is linked to the DC input voltage. The DC link aids in stabilizing the DC voltage for the inverter circuit and reducing any voltage fluctuations.
3. Pulse Width Modulation (PWM): The output voltage and frequency of the inverter are controlled using pulse width modulation methods. PWM includes rapidly turning on and off power semiconductor devices (like IGBTs or MOSFETs). The switching pulses' width and timing are changed to control the output waveform's size and shape.
4. Power Switching: The inverter circuit's power semiconductor components function as switches, enabling the regulated application of DC voltage to the load. The control circuitry drives these devices, which are commonly organized in a bridge form, such as a full-bridge or a half-bridge.
5. Control Circuitry: The inverter's control circuitry keeps track of several variables, including the output voltage, current, and frequency. To preserve the required output characteristics, it modifies the switching signals. To do the necessary computations and manage the inverter's functioning, the control circuitry may contain feedback loops, voltage and current sensors, microcontrollers, or digital signal processors (DSPs).
6. Output AC Waveform: The inverter produces a variable frequency AC waveform at the required voltage level by adjusting the width and timing of the switching pulses. Depending on the particular needs of the application, the output waveform may be sinusoidal, square wave, or modified square wave.

### 3.2. Types of Inverters Based on Output Waveform

Depending on how the circuit is designed, an inverter can generate either a square wave, a sine wave, a modified sine wave, a pulsed sine wave, or a near-sine pulse-width modulated wave (PWM). Square waves and quasi-square waves are output by the majority of common types of inverters. The total harmonic distortion (THD) is a measurement that can be used to determine how pure a sine wave is. At the point of connection for the client, the THD in the wave shape must be less than 3% according to the technical criteria that govern commercial power distribution systems. For systems that are going to be linked to a power grid, the IEEE Standard 519 specifies a THD of less than 5%.

The first of the two fundamental designs for generating home plug-in voltage from a source of lowervoltage DC is a switching boost converter, which generates a higher-voltage DC and then converts to AC. The second design generates household plug-in voltage directly. The line-frequency transformer is used to provide the output voltage in the second approach, which converts direct current to alternating current at the battery level.

**Square wave**

This is one of the most basic waveforms that an inverter design may generate, and it works well for low-sensitivity applications like lighting and heating. The "humming" noises that can be produced by square wave output when it is coupled to audio equipment makes it unsuitable for use with sensitive electronics in general. A square wave with a duty cycle of 50% is similar to a sine wave with 48% total harmonic distortion.

**Sine wave**

A sine wave inverter is a type of power inverter that generates an alternating current (AC) waveform that is composed of several sinusoidal steps. The term "pure sine wave inverter" is frequently used by manufacturers as a means of better differentiating the inverters that have outputs that contain significantly less distortion in comparison to the designs of inverters that employ a modified sine wave (three-step). The vast majority of consumer-grade inverters that are marketed as "pure sine wave inverters" do not, in fact, generate a smooth sine wave output; instead, they only generate a less choppy output than square wave (two-step) and modified sine wave (three-step) inverters. [Citation needed] This is the only difference between the three types of inverters. However, this is not particularly important for the majority of electrical devices because they are able to deal with the output quite competently.

A sine wave output is ideal in situations when power inverter devices are used in place of normal line power. This is due to the fact that many electrical goods are designed to function most effectively when they are supplied with a sine wave AC power supply. The sine wave that is provided by the ordinary electric utility will typically have a few minor faults, but it will occasionally have considerable distortion.

Sine wave inverters with more than three stages in the wave output are more complicated and have a much greater cost than modified sine wave inverters, which only have three steps, or square wave inverters, which only have one step, even if they are able to handle the same amount of power. Electronics that use modified sine wave electricity, such as personal computers and DVD players, are referred to as switchmode power supply, or SMPS, devices. AC motors that are directly driven on non-sinusoidal power may produce additional heat, may have different speed-torque characteristics, or may make more audible noise than when operating on sinusoidal power. All of these potential outcomes are possible.

**Modified sine wave**

Waveform produced by a cigarette lighter 12 volt DC to 120 V AC 60 Hz inverter

The sum of two square waves with one wave being delayed by one-quarter of the period with respect to the other wave produces the modified sine wave. The end result is a voltage step sequence that goes from zero to peak positive, then back to zero, then peak negative, and finally back to zero. A single square wave is a poor approximation of the shape of the resultant voltage waveform, which is more similar to the shape of a sinusoidal voltage waveform. Instead of producing a pure sine wave, the vast majority of affordable consumer power inverters generate a modified sine wave.

The ratio of the peak voltage to the RMS voltage for the waveform is the same as it is for a sine wave if the waveform is designed so that its peak voltage values are present for half of the cycle period. To adjust for variations in DC bus voltage, the DC bus voltage can be actively regulated, or the "on" and "off" times can be tweaked to keep the same RMS value output up to the DC bus voltage. Both of these options are available to the user. Altering the pulse width will cause a corresponding shift in the harmonic spectrum. When the pulses are at a width of each electrical cycle that is 130 degrees, a three-step modified sine wave has a THD that is 30%, which is the lowest possible value. This is a little bit less than what we would expect from a square wave.

With the help of a method known as pulse-width modulation (PWM), it is possible to alter the ratio of on time to off time in order to change the RMS voltage while keeping the frequency the same. In order to achieve the desired output, the gate pulses that have been created are distributed over the switches in a pattern that has been developed. The width of the pulses and the modulation frequency both have an effect on the harmonic spectrum that is produced by the output. It has been demonstrated that the least amount of distortion occurs in a three-level waveform when the pulses extend over 130 degrees of the waveform; nonetheless, the resulting voltage will still have approximately 30% THD, which is greater than the commercial norms for power sources that are grid-connected. Harmonic distortion in the current waveform, on the other hand, can cause pulsing torques and additional heating when induction motors are being used. Voltage harmonics are typically not a cause for worry when it comes to induction motor operation.

Modified sine wave power inverter devices are suitable for use with a wide variety of electrical appliances, particularly loads that are resistive in nature, such as conventional incandescent light bulbs. These types of loads allow for optimal performance from the inverter. Items that are powered by switchmode power supplies function nearly completely error-free; but, if the product also has a mains transformer, this component may overheat, depending on how minimally it is rated to handle the load.

Nevertheless, because of the harmonics that are connected with a modified sine wave, the load may work in an inefficient manner and generate a buzzing or humming sound while it is in use. Since the manufacturer's nominal conversion efficiency does not take harmonics into account, this has an effect not only on the efficiency of the system as a whole but also on individual components. Therefore, inverters that generate pure sine waves may give much higher efficiency than inverters that generate modified sine waves.

Due to the harmonic content, the majority of AC motors can be driven on MSW inverters; however, this will result in a drop in efficiency of approximately 20%. On the other hand, they might be rather loud. There is a possibility that a series LC filter that is tuned to the fundamental frequency will be of assistance.

The following is an example of a popular topology for a modified sine wave inverter that can be found in consumer power inverters: A microcontroller mounted on the circuit board quickly turns power MOSFETs on and off at a high frequency, typically about 50 kHz. The MOSFETs get their power from a low-voltage DC source directly (like a battery, for example). After that, the signal is passed via step-up transformers (in most cases, a number of smaller transformers are put in parallel in order to lower the total size of the inverter), which results in the signal having a greater voltage. After that, the output of the stepup transformers is filtered by the capacitors, which results in the production of a high voltage DC supply. The microcontroller then sends pulses through additional power MOSFETs that are connected to this DC supply in order to generate the modified sine wave signal at its conclusion.

Inverters with a higher level of complexity will use more than two voltages to create an approximation of a sine wave that has many steps. In comparison to an inverter that merely alternates positive and negative pulses, they can further lower the voltage and current harmonics as well as the total harmonic distortion; nevertheless, such inverters require additional switching components, which drives up the cost.

**Near sine wave PWM**

The example of pulse-width modulation (PWM) presented as a succession of pulses. In order to reduce the switching frequency, a low-pass filter that consists of series inductors and shunt capacitors is necessary. After being filtered, the resulting waveform is very close to being sinusoidal. When compared to the components that are necessary to smooth out a modified sine wave to an identical level of harmonic purity, the filtering components are more convenient and have a smaller footprint.

PWM is used by some inverters to generate a waveform that, after being low-pass filtered, can be converted back into a sine wave. These only need one DC source, like the MSN designs, but the switching happens at a much faster rate, generally many KHz, so that the variable width of the pulses can be smoothed out to form the sine wave. This is in contrast to the MSN designs, which require multiple DC supplies. It is possible to exercise precise command over both the harmonic content and the efficiency of the switching timing if a microprocessor is utilized to generate it.

### 3.3. Basic Design of Inverter

One simple configuration of an inverter circuit involves connecting DC power to a transformer via the center tap of the primary winding. In order to allow current to flow back to the DC source taking two distinct channels through one end of the primary winding and then the other, a relay switch is rapidly switched back and forth between its two different positions. Alternating current (AC) is produced in the secondary circuit of the transformer when the direction of the current in the primary winding of the transformer is switched around.

The electromechanical switching device has a moving contact that is supported by a spring in addition to two stationary contacts. A spring is what keeps the moveable contact against one of the stationary contacts, while an electromagnet is what pulls the movable contact to the opposite stationary contact. Because the operation of the switch interrupts the flow of current in the electromagnet, the switch continues to rapidly toggle between two states despite the fact that it does so continuously. There was a time when vacuum tube automotive radios made use of an electromechanical inverter switch that was known as a vibrator or buzzer. Door bells, buzzers, and tattoo machines all use a system that is quite similar to this one.

Transistors and a variety of other types of semiconductor switches have been integrated into inverter circuit designs ever since they became commercially accessible with acceptable power ratings. Certain ratings, in particular those for very large systems (several kilowatts), utilize thyristors, often known as SCR. SCRs have the capacity to be readily controlled over a variable firing range, which enables them to handle high amounts of power in semiconductor devices.

In contrast to the sinusoidal waveform that is typically seen in AC power supplies, the switch in the straightforward inverter that was described earlier in this paragraph generates a square voltage waveform when it is not coupled to an output transformer. This is because the switch only toggles between off and on. Periodic waveforms can be represented mathematically as the sum of an endless number of sine waves when Fourier analysis is utilized. The component of the sine wave that is called the fundamental component has the same frequency as the original waveform. The other sine waves that are included in the series are referred to as harmonics, and their frequencies are integral multiples of the fundamental frequency.

### 3.4. Advance Design of Inverter

Inverter designs can use a wide variety of control methods and power circuit topologies depending on the application.Several distinct design strategies each handle a unique set of concerns, the relative significance of which is determined by the specific application for which the inverter is intended. For instance, an electric motor in a vehicle that is in motion and being propelled forward can become a source of energy and, with the appropriate inverter topology (full H-bridge), can charge the vehicle's battery when the vehicle is slowing down or coming to a stop. In a similar fashion, the right topology, known as a full Hbridge, can invert the roles of "source" and "load." This means that if, for instance, the voltage is higher on the AC "load" side (by adding a solar inverter, which is similar to a gen-set, but solid state), then energy can flow back into the DC "source," also known as the battery.

There are two alternative fundamental control techniques that are dubbed basic frequency-variable bridge converter and PWM control. Both of these control strategies are based on the basic H-bridge topology. The switch in the upper left corner of this H-bridge circuit has been given the designation "S1," and the remaining switches are labeled as follows: "S2, S3, S4," moving counterclockwise.

The switches in the frequency-variable bridge converter's most fundamental iteration can be driven at the same frequency as the alternating current (AC) in the power grid. The pace at which the switches open and close, on the other hand, is what sets the frequency of the AC current. Positive voltage is supplied to the load whenever S1 and S4 are active but neither of the other two switches are activated, and vice versa. To modify the AC magnitude and phase, we could regulate whether the switches were on or off in their respective positions. We also had the option of controlling the switches in order to get rid of particular harmonics. Controlling the switches to produce notches, also known as 0-state areas, in the output waveform is one example of this. Another example is adding the outputs of two or more converters in parallel while shifting their phases in relation to one another is another.

PWM is yet another way that might be utilized. In contrast to the fundamental frequency-variable bridge converter, the PWM controlling approach simply makes use of two switches, designated S3 and S4, that are capable of operating at the frequency of the AC side or at any other low frequency. The behavior of the other two switches, which were much faster and commonly operated at a frequency of 100 kilohertz, was similar to that of a voltage whose magnitude was changing over a longer period of time since they produced square voltages of the same magnitude but for different time durations.

These two approaches result in distinctively dissimilar harmonics. In the case of the first one, the Fourier Analysis would reveal that the magnitude of the harmonics is equal to 4/(pi*k), where k represents the order of the harmonics. As a result, the vast majority of the energy carried by harmonics is contained inside the lower order harmonics. As a result of the rapid switching that occurs during the PWM approach, the harmonics' kinetic energy is located at higher frequencies than it would be at other strategies. Due to the unique properties of their harmonics, the requirements for THD and harmonics removal are distinct from one another. The idea of "waveform quality" describes the level of distortion induced by harmonics in the same way as "THD" does. The quality of the AC waveform that is created directly by the H-bridge, as was indicated previously, is not going to be as excellent as we would like it to be.

The problem of poor waveform quality can be solved in a variety of different ways. The waveform can be filtered using capacitors and inductors in various configurations. Filtration can be applied to either the main or the secondary side of the transformer, or it can be applied to both sides of the transformer if the design contains a transformer. The application of low-pass filters allows the fundamental component of the waveform to flow through to the output while restricting the passage of the harmonic components. This is accomplished by allowing only the fundamental component to pass through. A resonant filter may be utilized if the inverter is intended to deliver power at a consistent frequency. In order to function properly, an adjustable frequency inverter requires that the filter be tuned to a frequency that is higher than the fundamental frequency's upper limit.

Because the majority of loads have inductance, feedback rectifiers or antiparallel diodes are frequently connected across each semiconductor switch. This is done in order to provide a channel for the peak inductive load current when the switch is turned off. The antiparallel diodes are relatively comparable to the freewheeling diodes that are utilized in the circuitry of the AC/DC converters.

### 3.5. H-bridge Square Wave Inverter

The polarity of a voltage that is being applied to a load can be switched using an electrical circuit known as an H-bridge. Circuits like these are frequently used in robotics and other applications to enable DC motors to run in either the forward or reverse direction. The name comes from the typical representation of the schematic in which the four switching elements are laid out as the "H" branches of a letter, and the load is laid out as the "H" crossbar.

H bridges are utilized in the majority of power electronics, including power inverters, DC-to-AC converters, AC/AC converters, the DC-to-DC push–pull converter, the isolated DC-to-DC converter, the majority of motor controllers, and many other types of power electronics. Specifically, a bipolar stepper motor is usually always driven by a motor controller that contains two H bridges. This is the case virtually all of the time.

The name "H-bridge inverter" refers to the shape of the device, which resembles the letter "H." The creation of an AC output waveform is made possible by the H-bridge topology, which also permits bidirectional control of the current flow. It comprises of four power switches grouped in the shape of an H, which are commonly solid-state components like transistors or IGBTs. Typically, the switches are identified as Mosfet1, Mosfet2, Mosfet3, and Mosfet4. Between the two H-bridge connector points, the load is connected. S is the control signal (a provided gate voltage to turn on and off the transistors) which is connected directly to the gate of Mosfet1 and Mosfet2. And its compliment signal is given to mosfet3 and Mosfet4. Now, if S=1, current can go through Mosfet1 and go through the load to Mosfet2 and turn back to the source. And when S=0, current can go through Mosfet3 and go through the load to Mosfet3 and turn back to the source.

An H-bridge inverter generates an AC output waveform by switching the power switches in a predetermined manner. Bidirectional current flow is made possible by reversing the polarity of the output voltage by adjusting the switching states of the switches. Usually, a microcontroller or specialized control circuit is used to operate the switches. The code in microcontroller is predefined and its action does not depend on the inverters output. That is the reason why the control algorithm does not have any feedback branch.

When S=1

$$v_o = v_s$$

When S=0

$$v_o = -v_s$$

Therefore,

$$v_o = (2S - 1)v_s$$

The mathematical model of this equation is simple and given in the following figure 14.

![Figure 13. H-bridge Inverter Schematic.](images/fig13_hbridge_schematic.png)

*Figure 13. H-bridge Inverter Schematic.*

![Figure 14. Mathematical Model of H-bridge Inverter.](images/fig14_hbridge_math_model.png)

*Figure 14. Mathematical Model of H-bridge Inverter.*

If we compare it with the ideal sign wave signal, we get some errors. By using RMSE method we find the error amount is, (RMSE) = 109.6257V

![Figure 15. Output voltage vs time.](images/fig15_hbridge_output.png)

*Figure 15. Output voltage vs time.*

### 3.6. Three phase PWM inverter

An inverter that transforms DC electricity into three-phase AC power is known as a three-phase inverter. It is frequently utilized in commercial and industrial settings where three-phase motor operation is necessary, including grid-connected systems, motor drives, and industrial automation. A three-phase inverter operates on a similar basis as a single-phase inverter, but it produces three sets of AC voltages that are phase-shifted by 120 degrees from one another. The three-phase inverter's control circuitry continually checks the output voltages and currents to maintain the required output characteristics and manage the flow of electricity. The inverter may modify the switching signals and modulation methods to alter the output three-phase AC waveform's amplitude, frequency, and phase relationship. In general, a three-phase inverter uses a bridge arrangement, PWM methods, and control circuits to convert DC power into three-phase AC power. The requirements of the application and the intended output characteristics determine the precise design and control method.

It is made of 6 switches (Q1, Q2, Q3, Q4, Q5 and Q6). The switches are usually transistors. The switches turn on and off creating a PWM signal on the output. Pulse width modulation (PWM) methods are used by the inverter to regulate the output voltage and frequency. PWM includes rapidly turning on and off the power semiconductor switches. To control the size and shape of the output waveform for each phase, the switching pulses' width and timing are changed. The signal is made in such a way that its duty-cycle is high when the reference sign signals amplitude is high and vice versa. The PWM is a special form of pulse signal. Where infinite number of sign waves can be found by performing Fourier series on it. But the base frequency of all the derived sine frequencies will be the desired output voltage frequency., therefore, if we cutout all the higher frequencies but the base, we will be able to have smooth perfect on the output. So, the output high voltage PWM can be fed through a low pass filter to cutoff all the frequencies except the base required sign wave. Then the almost sign signal can be fetched into load. The value of the capacitor and inductor can be calculated through the lowpass cutoff frequency, $f_c = \frac{1}{2\pi RC}$. The fc is defined, then R and C remains variable. We will select a suitable capacitance for the filter and then we can choose the suitable resistance in order to make the filter work. Here, the capacitor will smoothen up the voltage. On the other hand, the inductor will smoothen the current. After filtering the signal can be fed to the load. The load will get sine wave of voltage and current. Making it perfect to run AC machines. Properties of 3 phase inverter follows:

**Bridge Configuration:** A three-phase bridge or a three-leg inverter are two examples of the bridge configurations frequently used by three-phase inverters. Three sets of power semiconductor switches are used in this setup, each of which is coupled to a different phase of the output. Typically, the switches are metal-oxide semiconductor field-effect transistors (MOSFETs) or insulated gate bipolar transistors (IGBTs).

**Pulse Width Modulation (PWM):** To regulate the output voltage and frequency, the inverter uses pulse width modulation (PWM) methods. PWM includes rapidly turning on and off the power semiconductor switches. To control the size and shape of the output waveform for each phase, the switching pulses' width and timing are changed. (Basics of PWM generation: Appendix A)

**Gate Drive Circuitry:** The inverter's control circuitry keeps an eye on a number of variables, including the DC input voltage, output currents, and frequency. To retain the required output characteristics and control the power flow, it modifies the switching signals. To do the necessary computations and manage the inverter's functioning, the control circuitry may contain feedback loops, voltage and current sensors, microcontrollers, or digital signal processors (DSPs).

**Output Three-Phase AC Waveform:** The power semiconductor switches are switched in a specified manner by the three-phase inverter to produce a three-phase AC waveform. Depending on the intended waveform, the switching pattern modifies the output voltage and frequency. The three voltage sets that the inverter produces are generally sinusoidal and phase-shifted by 120 degrees from one another.

**Power conversion:** The bridge arrangement of the inverter receives the DC input voltage. The inverter transforms the DC electricity into three sets of AC voltages by carefully switching the power semiconductor switches. These AC voltages can be linked to a three-phase grid system or utilized to power three-phase loads like motors.

![Figure 16. Three phase inverter schematic diagram.](images/fig16_inverter_3ph_schematic.png)

*Figure 16. Three phase inverter schematic diagram.*

The controller circuit contains a virtual or low amplitude sign wave. Which is then compared with a high frequency (multiplied by any multiple of 3) triangular wave signal and thus creates a PWM output. The signal is shifted by 120° and made 3 copies of it. All the copies are then compared with the same triangular wave and create PWM signals. The signals then fed to the gates of each row. The compliments of these signals are also necessary. 1 row cannot get connected at the same time. It may cause a very large amount of current to heat up and damage the circuit. So, the complement of these PWM is fed to its respective MOSFET connected to its series in each row. Here, S4 is complement of S1, S6 is complement of S3, S2 is complement of S5. All the Ss then connected to the gates of the circuit. Then the inverter circuit does its job and converts DC to AC.

![Figure 17. Control algorithm of Inverter.](images/fig17_inverter_control.png)

*Figure 17. Control algorithm of Inverter.*

The output voltage and current are very much like sine wave. And if we compare it with ideal sine wave, we get RMSE of 0.07174V.the output ideal sine wave has amplitude of Vs and Vs/R respectively with the same frequency and the same phase shift as the reference sine signal.

| (a) | (b) |
|---|---|
| ![Figure 18 (a)](images/fig18a_inverter_voltage.png) | ![Figure 18 (b)](images/fig18b_inverter_current.png) |

*Figure 18. Output (a) voltage and (b) current waveform.*

## Chapter 4. Modeling and Simulation of Rectifier

### 4.1. Introduction

An electronic component or circuit known as a rectifier transforms alternating current (AC) to direct current (DC). It is frequently utilized in numerous applications that call for a DC power supply, including battery chargers, motor drives, and power supplies for electronic equipment.

A rectifier's primary function is to change a steady AC voltage or current into a fluctuating DC voltage or current. This procedure uses diodes to periodically reverse the direction of the current flow. Diodes are electronic parts that only permit one direction of current flow.

![Figure 19. Schematic diagram of rectifier.](images/fig19_rectifier_schematic.png)

*Figure 19. Schematic diagram of rectifier.*

The input is AC voltage with 230V amplitude. The diodes make the current move in a single direction therefore the output voltage drop remains in the following direction making the output voltage DC. But we can see some small fluctuations or variations or ripples in the direct current (DC) output voltage. The ripple voltage in the output depends on the parallel capacitance at the output. The more output capacitance is placed the less ripple voltage will occur. In the following case, calculated RMSE by comparing it with ideal DC voltage of 230V is 16.8811V for capacitance at the output of 1e-4 C.

![Figure 20. Output voltage of Rectifier (C=1e-4C).](images/fig20_rectifier_output.png)

*Figure 20. Output voltage of Rectifier (C=1e-4C).*

We have considered different values of output parallel capacitance and measured the RMSE for each case. Table 1 contains the data and figure 21 shows how RMSE gradually decreases with the increment of capacitance.

| Capacitance (C) | RMSE (V) |
|:---:|:---:|
| 5e-5 | 26.5547 |
| 1e-4 | 16.8811 |
| 1.5e-4 | 13.6562 |
| 2e-4 | 11.3203 |

*Table 1. RMSE against output capacitance.*

![Figure 21. RMSE vs output capacitance.](images/fig21_rmse_vs_capacitance.png)

*Figure 21. RMSE vs output capacitance.*

### 4.2. Rectifier Voltage Drop

Real rectifiers have the defining trait of reducing the input voltage by some amount (the voltage drop for silicon devices is typically 0.7 volts in addition to an equivalent resistance, which is typically nonlinear), and at high frequencies, they distort waveforms in other ways. In contrast to an ideal rectifier, it loses part of the power that it receives.

Due to the voltage drop that occurs across the diodes during rectification, there is typically a loss from the peak input voltage to the peak output voltage. This loss is caused by the diodes' built-in voltage drop, which is around 0.7 V for regular silicon p–n junction diodes and 0.3 V for Schottky diodes. When a center-tapped secondary is used for rectification, either half-wave or full-wave rectification will result in a peak voltage loss of one diode drop. There is a loss of two diode drops while using bridge rectification. This results in a lower output voltage and places restrictions on the maximum output voltage that may be achieved while rectifying a very low alternating voltage. Due to the fact that diodes do not conduct current below this voltage, the circuit only allows current to flow through for a fraction of each half-cycle. This results in brief intervals of zero voltage appearing between each "hump" since the instantaneous input voltage is lower than one or two diode drops.

In high-voltage applications such as HVDC power transmission systems, peak loss is not a significant factor; nevertheless, it is quite essential for low-voltage rectifiers (for example, those with a voltage of 12V or less).

### 4.3. Output Smoothing

Both half-wave and full-wave rectification are capable of producing unidirectional current; however, neither one can maintain a constant voltage. For a half-wave rectifier, the ripple voltage component at the source frequency is significant, whereas for a full-wave rectifier, the ripple voltage component at the source frequency is twice as significant. Peak-to-peak voltage is often how ripple voltage is specified. A smoothing circuit or filter is required in order to convert a rectified AC source into a constant DC output. In its most basic form, this component can consist of nothing more than a capacitor (which can serve not only as a smoothing capacitor but also as a reservoir, buffer, or bulk capacitor), choke, resistor, Zener diode and resistor, or voltage regulator, all of which are positioned at the output of the rectifier. In actual practice, the majority of smoothing filters make use of numerous components in order to minimize ripple voltage as effectively as possible to a level that the circuit can tolerate.

During the portion of the AC cycle in which the AC source does not supply any power—that is, during the time in which the AC source switches the direction in which current is flowing—the filter capacitor will release the energy that it has been storing up until that point.

## Chapter 5. Discussion

Average model of Converters, Inverter and Rectifier is derived here, and they are verified by RMSE method. The amount of error is less hence it proves their usability.

The mathematical model of the converters is shown in Table 2. Here the output voltage $v_o$ and inductor current $i_L$ are state variables. S is the on/off state of the MOSFET which is functioned by controller circuit which works according to given control algorithms.

| Converter Type | Output Voltage | Inductor Current |
|---|---|---|
| Buck | $\dfrac{dv_o}{dt} = \dfrac{i_L - \frac{v_o}{R}}{C}$ | $\dfrac{di_L}{dt} = \dfrac{Sv_s - v_o}{L}$ |
| Boost | $\dfrac{di_L}{dt} = \dfrac{v_s - v_o(1-S)}{L}$ | $\dfrac{di_L}{dt} = \dfrac{v_s - v_o(1-S)}{L}$ |
| Buck-boost | $\dfrac{dv_o}{dt} = \dfrac{(1-S)i_L}{C} - \dfrac{v_o}{RC}$ | $\dfrac{di_L}{dt} = \dfrac{Sv_i - (1-S)v_o}{L}$ |

*Table 2. Mathematical models of the DC-DC Converters.*

The mathematical model inverter was derived from direct relation between output voltage and input states. Inverter works in a predefined way, so its control algorithm is not present. The RMSE of square wave inverter is quite high here the RMSE of 3phase PWM inverter is very low. But there are advantages of square wave inverter. Advantages and disadvantages are follows:

| Advantages | Disadvantages |
|---|---|
| Square wave inverters can be more affordable because of their relatively straightforward design and installation. | Significant harmonic distortion is produced by square wave inverters, which may cause interference and degrade efficiency. |
| A square wave input can be used to power several common electrical appliances, including incandescent lights and resistive loads. | Modern appliances need more steady and sinusoidal waveforms to function properly, including motors, electronics, and other sensitive equipment. |
| In the market, square wave inverters are readily accessible and simple to locate. | Square wave inverters can create greater heat in equipment that isn't made to handle square wave input because of the high harmonic content, which could cause an early failure. |

*Table 3. Advantages and disadvantages of square wave inverter*

An inverter that uses pulse width modulation methods to produce a more precise output waveform is known as a PWM inverter. PWM includes rapidly turning on and off power semiconductor devices while adjusting the width of the switching pulses to regulate the average output voltage. Advantages and disadvantages of PWM inverter are follows:

| Advantages | Disadvantages |
|---|---|
| The majority of appliances and electronic equipment require a roughly sinusoidal output waveform, which PWM inverters can deliver. | PWM inverters are more expensive than square wave inverters because of their more complicated design and execution. |
| PWM inverters' regulated switching lowers the level of harmonic distortion, which boosts efficiency and lowers interference. | Power semiconductor devices and other components may experience increased stress from the high-frequency switching of PWM inverters, potentially shortening their lifespan. |
| PWM inverters work with many different appliances, including motors, electronics, and delicate machinery. | Due to the high-frequency switching of PWM inverters, there may be a need for extra filtering and shielding techniques. |

*Table 4. Advantages and disadvantages of PWM inverters.*

Rectifier is one of the simplest power converters hence gives a very little RMSE. As we can see the curve in figure 21 goes gradually downwards as the capacitance increases. The RMSE does not decrease in linear order but somewhat in exponential form. Therefore, we can consider that ion infinite capacitance we will have zero error from the rectifiers output, which is physically impossible to achieve. But it refers to the fact that the RMSE is variable yet still perfection can be achieved by increasing capacitance. The rectifier seems perfect now, but there are other forms of loss present in this device. One of the major flows is that the amplitude of the DC voltage will be always less than the AC amplitude. The diodes drop a specific amount of voltage from anode to cathode. (More info on Si diode forward bias voltage drop: Appendix B) The following amount will be taken from the DC output voltage as a form of diode forward bias voltage drop. A diode's architecture and the materials used in its manufacture determine the forward voltage drop across it. The forward voltage drops for silicon diodes, which are the most used variety, is normally between 0.6 and 0.7 volts. The forward voltage drop for germanium diodes is smaller, at 0.2 to 0.3 volts. Depending on the specific diode and the amount of current flowing through it, the forward voltage drop may vary slightly. It's crucial to remember that the forward voltage drop is a range rather than a set figure. Variables like temperature, current, and others can affect the voltage drop. Manufacturers supply datasheets for diodes that detail the normal forward voltage drop and any changes under different situations. Here for high frequency inverter, we consider using Schottky diodes. To overcome the barrier in a Schottky diode each electron needs to overcome the Schottky barrier to flow.

## Conclusion

Power electronic converters are now used in a wide variety of applications that perform essential tasks in today's modern civilization. A few examples of these kinds of applications include those that convert renewable energy sources, electric vehicle applications, and power distribution devices, to mention just a few. These converters play critical roles in each of these types of applications. The operation of power converters in an extremely demanding environment—which requires a performance set to be ensured along with stringent real-time constraints—renders the necessity of well-performing control structures an absolute must. This makes the importance of having such structures as an absolute necessity.

The modeling tools that were built in the first portion give sufficient generality to be applied (perhaps with minimal changes) to any form of switching converter. The control methods that were discussed in the second half of the article began by offering new perspectives on linear control that is based on small-signal models. This type of control is straightforward and easy to understand, but it is not robust because it relies on approximations. A second class of nonlinear control systems is designed to mitigate this problem. These approaches primarily make use of large-signal nonlinear models and produce control structures that are highly complex, such as feedback linearization or passivity-based control, or control structures that are less complex and use variable-structure sliding mode control.

The discussion was geared toward students who had already demonstrated an adeptness in the fundamentals of control systems theory and power electronic circuits. The offered information can be applied in order to implement control laws either in analog or in digital form and can also be used in order to examine the behavior of open-loop and closed-loop power electronic converters. The discussion has been focused mostly on instructional objectives; nonetheless, the concerns that have been discussed point to several research avenues that have not yet been thoroughly investigated.

An explanation of the chapter's subject matter was often presented at the beginning of each chapter in this book, and this was followed by an algorithm that outlined a methodical approach to resolving the issue at hand. The meat and potatoes of each chapter were made up of application examples and case studies, both of which assisted the reader in better understanding the primary concerns. At last, the reader was given the opportunity to put the new information into practice by working through a series of problems, both solved and unresolved, which were included at the conclusion of each chapter.

As is the case with many other engineering systems, none of the currently available control strategies for power converters can be deemed the "best." Any strategy that is selected will need to be modified to the original data of each application and will, in most cases, be the result of appropriately trading off cost (in terms of complexity) and performance (for example, regulation quality and robustness).

## References

[1] Seddik Bacha, Iulian Munteanu,Antoneta Iuliana Bratcu.Power Electronic Converters Model and Control with Case Studies

[2] Abareshi Mohammad,Sadeghi Erfan,Hamzeh Mohsen,Saif Mehrdad,Alavi Seyed Mohammad Mahdi. Multi-purpose controllable electrochemical impedance spectroscopy using bidirectional DC–DC converter[J]. Journal of Energy Storage,2022,55(PD).

[3] Zhu Yingda,Xiao Muxuan,Ouyang Honglin,Liu Qisheng,Wang Liang. Predictive deadbeat average model control for phase‐shifted full‐bridge DC/DC converter[J]. IET Power Electronics,2022,16(3).

[4] Caseiro Luís,Caires Diogo,Mendes André. Prototyping Power Electronics Systems with Zynq-Based Boards Using Matlab/Simulink—A Complete Methodology[J]. Electronics,2022,11(7).

[5] Andriyanov A I. Investigating the dynamics of a buck converter with time-delay feedback control[J]. IOP Conference Series: Materials Science and Engineering,2022,1227(1).

[6] Pandey Shashwat,Banerjee Sandeep,Jayan Akhil,Singh Kshitij,Sharma Sandeep,Singh Bharat. Average model of DC-DC converters including the effect of coil resistance for practical analysis[J]. Journal of Information and Optimization Sciences,2022,43(1).

[7] Hasan Alrajhi. A Generalized State Space Average Model for Parallel DC-to-DC Converters[J]. COMPUTER SYSTEMS SCIENCE AND ENGINEERING,2022,41(2).

[8] Moraes Pedro H. F.,Reis Alex,Filho Anésio de L. F.. Novel time‐domain average model for harmonic current prediction in photovoltaic and wind power units[J]. International Transactions on Electrical Energy Systems,2021,31(12).

[9] Faifer Marco,Piegari Luigi,Rossi Marco,Toscani Sergio. An Average Model of DC–DC Step-Up Converter Considering Switching Losses and Parasitic Elements[J]. Energies,2021,14(22).

[10] Jin Hao,Wang Jianhua,Zhao Jianfeng. General average model of T-type three-level converter for active compensation circuit of distribution network[J]. Energy Reports,2021,7(S6).

[11] Radhakrishnan* Saktheeswaran,Duraisamy Murali. Design and Performance Analysis of Effective Controllers for Multi-level DC to DC Cascaded Boost Converter[J]. Tehnički vjesnik,2021,28(4).

[12] Górecki Krzysztof. Influence of the Semiconductor Devices Cooling Conditions on Characteristics of Selected DC–DC Converters[J]. Energies,2021,14(6).

[13] Erni Ivan Ruiz,Vidal Idiarte Enric,Calvente Javier,Guasch Pesquer Luis. Small Signal Modelling for Variable Frequency Control With Maximum Efficiency Point Tracking of DAB Converter[J]. IEEE ACCESS,2021,9.

[14] Engineering; Findings on Engineering Discussed by Investigators at University of British Columbia (A Unified Arm Module-based Average Value Model for Modular Multilevel Converter)[J]. Journal of Engineering,2020.

[15] Azer Peter,Rodriguez Romina,Guo Jing,Gareau Jacob,Bauman Jennifer,Ge Hao,Bilgin Berker,Emadi Ali. Time-Efficient Integrated Electrothermal Model for a 60-kW Three-Phase Bidirectional Synchronous DC–DC Converter[J]. IEEE Transactions on Industry Applications,2020,56(1).

[16] Moez Besbes,Salim Hadj Sad,Faouzi M’Sahli,Monther Farza. On FPGA Implementation of a Continuous-Discrete Time Observer for Sensorless Induction Machine using Simulink HDL Coder[J]. International Journal of Advanced Computer Science and Applications (IJACSA),2017,8(6).

[17] FARIDA MEMON , AAMIR HUSSAIN MEMON , SHAHNAWAZ TALPUR , FAYAZ AHMED MEMON , RAFIA NAZ MEMON. Design and Co-Simulation of Depth Estimation Using Simulink HDL Coder and Modelsim[J]. Mehran University Research Journal of Engineering and Technology,2016,35(3).

[18] 3 - Power Electronics - Converter Control - CUB_哔哩哔哩_bilibili

[19] 【技术干货】春日上新！期待已久的 DC/DC 转换器基础知识来啦~_哔哩哔哩_bilibili

[20] T2 -Fundamentals of High-Frequency DC-DC Converter_哔哩哔哩_bilibili

## Appendix A

**PWM generation basic:**

![Appendix A. PWM generation](images/appendixA_pwm.png)

Here, the top graph represents the output PWM. Bottom blue graph is the reference high frequency saw tooth. The yellow graph of the bottom figure is the PI signal. When the yellow curve goes up, the duty cycle decreases. The duty cycle is 0% when the yellow curve has value of 60 and the duty cycle is 100% when its 0(zero).

## Appendix B

**DC analysis of Si diode:**

![Appendix B. DC analysis of Si diode](images/appendixB_diode.png)

The current through a diode goes up to almost infinite after 800mV or 0.8V is given to a diode on forward bias configuration. Therefore, the voltage drop across the diode will be 0.8V. This loss is unavoidable. And for this reason, output DC voltage of a rectifier is always less than AC amplitude.

## Acknowledgement

I am indebted to my supervisor, Mr Liujin (刘晋), for his invaluable guidance, support, and encouragement throughout this graduation project (thesis). He has mentored me with patience and consideration and has always been there for me. I've benefited greatly from his knowledge and experience in the field. He has shared his insights and ideas with me and given me constructive feedback and writing suggestions. I appreciate his kindness and cooperation. I also want to express my appreciation to North China Power University for allowing me to pursue my degree in Electrical engineering and it’s automation at the School of Electrical and Electronic Engineering. During my studies, the university provided me with outstanding facilities, resources, and services for which I am extremely grateful. I am also appreciative of the department's faculty and individuals for their assistance and support.

---

### Simulink models

The `models/` folder holds the Simulink models used in the thesis (MATLAB with Simulink and Simscape Electrical): `buck.slx`, `buck_math.slx`, `boost.slx`, `buck_boost.slx`, `buck_boost_math.slx`, `hbridge.slx`, `hbridge_math.slx`, `inverter.slx`, `rectifier.slx`. `hbridge.slx` was adapted from a 2015 model whose file properties name its author as Rajarajan.
