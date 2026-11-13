# 🧪Examples

This section contains example code and basic software projects designed to help you get started with the **C2000 Control Cards**.

The examples provide a starting point for development and demonstrate basic functionality of the control cards, peripherals, and available interfaces.

## 🔌M.2 Examples (TMS320F28P65x)

Example projects and source code for development using the **M.2 Control Card**.

### 👋Project 01 – Embedded Hello World - LED Blinking

![GPIO](https://img.shields.io/badge/Peripherals-GPIO-blue)
![Timer](https://img.shields.io/badge/Peripherals-CPU_Timer-orange)
![Interrupt](https://img.shields.io/badge/Mechanism-Interrupt-green)

#### 1. Project Description

The purpose of this project is to demonstrate the configuration of a GPIO digital output and the use of a hardware timer CpuTimer0 to generate periodic interrupts.

An LED connected to pin **GPIO200** periodically changes its state. The output state is toggled inside the timer interrupt service routine (ISR).

#### 2. Technical Specifications

| Parameter | Value |
|:---|---:|
| System clock frequency (SYSCLK) | 200 MHz |
| GPIO pin | GPIO200 |
| Peripheral module | CPU Timer |
| Timing mechanism | Interrupt |
| Blinking period | 1 s |
| Duty cycle | 50 % |

#### 3. Operating Principle

After microcontroller initialization, GPIO200 is configured as a digital output. The hardware timer is then configured to generate an interrupt every **500 ms**.

Each time the interrupt occurs, the logic level of GPIO200 is toggled, changing the LED state.

##### Timing Diagram

<p align="center">
 <img src="https://github.com/RpatrikR/C2000-ControlCards/blob/main/docs/images/Example_Images/CpuTimer.svg" width="1200">
</p>

#### 4. Timer Configuration Calculation

The required timer interrupt period is 500 ms. Assuming no additional clock prescaling and system clock frequency of 200 MHz, then value of period register PRD is:

$$ PRD = T_{timer} f_{sysclk} - 1 = 0,5 . 200 . 10^6 - 1 = 99\ 999\ 999$$ 

Therefore, the timer generates an interrupt after 100 million clock cycles.

#### 5. Initialization Procedure

1. Initialize the microcontroller system clock (SYSCLK = 200 MHz).
2. Enable the timer interrupt in the PIE and CPU interrupt system.
3. Configure GPIO200 as a digital output.
4. Set the initial LED state.
5. Configure CPU Timer with a period of 500 ms.
6. Start the timer.

#### 6. Interrupt Service Routine

Each timer interrupt toggles the output state of GPIO200.

```c
__interrupt void cpuTimer0ISR(void)
{
    GPIO_togglePin(200);

    // Acknowledge interrupt
    Interrupt_clearACKGroup(INTERRUPT_ACK_GROUP1);
}
```

#### 7. Expected Result

The LED STS connected to GPIO200 blinks periodically with a period of 1 second. The LED remains ON for 500 ms and OFF for 500 ms.

#### 8. Download
- [Hello_World_Example (.zip)](https://github.com/RpatrikR/C2000-ControlCards/blob/main/examples/ControlCard_HelloWorldExample.zip)


##### Key Concepts Demonstrated

- GPIO digital output configuration.
- CPU Timer configuration.
- Hardware interrupt mechanism.
- Interrupt Service Routine (ISR) implementation.






### 👋Project 02 – Three-phase PWM + ADC + Transformations
![GPIO](https://img.shields.io/badge/Peripherals-GPIO-blue)
![Timer](https://img.shields.io/badge/Peripherals-CPU_Timer-orange)
![PWM](https://img.shields.io/badge/Peripherals-ePWM-red)
![ADC](https://img.shields.io/badge/Peripherals-ADC-yellow)
![Interrupt](https://img.shields.io/badge/Mechanism-Interrupt-green)

## 1. Project Description

The purpose of this project is to demonstrate the generation of three-phase PWM signals synchronized with ADC sampling and the implementation of inverse Park and inverse Clarke transformations.

Three ADC channels are sampled simultaneously using an ePWM-triggered ADC conversion. Once the conversions are completed, an ADC interrupt is generated.

Inside the ADC interrupt service routine (ISR), a reference angle is generated using a sawtooth signal. This angle, together with user-defined d-axis and q-axis reference values, is processed by the inverse Park and inverse Clarke transformations.

The resulting three-phase reference signals are converted into PWM duty cycles and written to the compare registers of three ePWM modules.

## 2. Technical Specifications

| Parameter | Value |
|:---|---:|
| System clock frequency | 200 MHz |
| PWM frequency | 10 kHz |
| PWM counter mode | Up-Down |
| PWM modules | ePWM1, ePWM2, ePWM6 |
| ADC trigger source | ePWM1 SOCA |
| ADC trigger event | Counter = PRD |
| ADC interrupt | ADCAINT1 |
| ADC sampling frequency | 10 kHz |
| Reference angle frequency | 100 Hz |
| Reference angle range [pu] | 0–1 |
| Number of measured signals | 3 |
| Number of PWM phases | 3 |

## 3. PWM Configuration

Three ePWM modules are used to generate the three-phase PWM signals:

- ePWM1 – Phase A
- ePWM2 – Phase B
- ePWM6 – Phase C

All three PWM modules operate at a switching frequency of 10 kHz using the Up-Down counter mode.

### PWM Output Configuration

| PWM Module | Output | GPIO Pin |
|:---|:---|---:|
| ePWM1 | PWM1A | GPIO0 |
| ePWM1 | PWM1B | GPIO1 |
| ePWM2 | PWM2A | GPIO2 |
| ePWM2 | PWM2B | GPIO3 |
| ePWM6 | PWM6A | GPIO10 |
| ePWM6 | PWM6B | GPIO11 |


### PWM Synchronization

The ePWM1 module acts as the master PWM module and provides the ADC trigger event.

The PWM counter operates in Up-Down mode, counting from zero to the period value (PRD) and then back to zero.

The PWM switching frequency is given by:

\[
f_{PWM}=\frac{f_{TBCLK}}{2\cdot TBPRD}
\]

where:

- \(f_{TBCLK}\) – Time-Base clock frequency
- \(TBPRD\) – Time-Base period register value

For a PWM frequency of 10 kHz:

\[
TBPRD=\frac{f_{TBCLK}}{2\cdot 10\,000}
\]

## 4. ADC Configuration and Sampling

The ADC conversion is triggered by the ePWM1 module using the SOCA (Start of Conversion A) event.

The trigger event is configured to occur when the PWM counter reaches its period value (PRD).

Three analog input channels are sampled:

| ADC Module | Input Channel |
|:---|:---|
| ADCA | ADCINA1 |
| ADCB | ADCINB6 |
| ADCC | ADCINC4 |

All three channels are triggered by the same ePWM1 SOCA event, allowing synchronized sampling.

After the conversions are completed, the ADCAINT1 interrupt is generated.

### ADC Sampling Sequence

1. ePWM1 counter reaches PRD.
2. ePWM1 generates the SOCA trigger.
3. ADC conversions are started on ADCA, ADCB and ADCC.
4. The three analog input channels are converted.
5. ADCAINT1 interrupt is generated after the required conversions are completed.
6. The ADC interrupt service routine processes the acquired data.

**Important:** The interrupt configuration must ensure that all three ADC conversions are completed before their results are used in the ISR.

## 5. Reference Angle Generation

Inside the ADC interrupt service routine, a normalized sawtooth reference signal is generated.

The signal periodically increases from 0 to 1 and represents the electrical angle used by the inverse Park transformation.

The reference signal frequency is 100 Hz.

The corresponding period is:

\[
T_{\theta}=\frac{1}{100}=10\,ms
\]

Since the ADC sampling frequency is 10 kHz, the number of samples per reference signal period is:

\[
N=\frac{10\,000}{100}=100
\]

Therefore, the reference angle is updated every ADC interrupt and completes one cycle after 100 samples.

The normalized angle can be converted into radians:

\[
\theta=2\pi\cdot\theta_{norm}
\]

where:

\[
0\leq\theta_{norm}<1
\]

## 6. Inverse Park Transformation

The inverse Park transformation converts the rotating reference components in the d-q coordinate system into stationary components in the α-β coordinate system.

The inputs are:

- d-axis reference value (\(d\))
- q-axis reference value (\(q\))
- Reference angle (\(\theta\))

The transformation is defined as:

\[
\alpha=d\cos(\theta)-q\sin(\theta)
\]

\[
\beta=d\sin(\theta)+q\cos(\theta)
\]

The resulting α and β components are passed to the inverse Clarke transformation.

## 7. Inverse Clarke Transformation

The inverse Clarke transformation converts the stationary α-β components into three-phase reference signals.

The resulting phase references are:

\[
a=\alpha
\]

\[
b=-\frac{1}{2}\alpha+\frac{\sqrt{3}}{2}\beta
\]

\[
c=-\frac{1}{2}\alpha-\frac{\sqrt{3}}{2}\beta
\]

The resulting signals a, b and c represent the three-phase reference waveforms used for PWM generation.

## 8. PWM Duty Cycle Generation

The three-phase reference signals are converted into PWM compare values.

The resulting compare values are written to the corresponding ePWM compare registers:

| Phase | PWM Module | Compare Register |
|:---|:---|:---|
| Phase A | ePWM1 | CMPA |
| Phase B | ePWM2 | CMPA |
| Phase C | ePWM6 | CMPA |

The compare values determine the duty cycles of the individual PWM outputs.

The PWM compare registers are updated during the ADC interrupt service routine.

To ensure glitch-free PWM operation, shadow compare registers and synchronized shadow-to-active loading should be used.

## 9. Software Execution Flow

The overall operation of the application can be summarized as follows:

```text
             System Initialization
                      |
          +-----------+-----------+
          |                       |
      GPIO Setup              ADC Setup
          |                       |
      PWM Setup              ADC Channels
          |                       |
      ePWM1 Start             ADC Enable
          |                       |
          +-----------+-----------+
                      |
              PWM Counter = PRD
                      |
                 ePWM1 SOCA
                      |
              ADC Conversions
                      |
                 ADCAINT1
                      |
              Generate Angle
                 (0 to 1)
                      |
             Inverse Park Transform
                 (d, q, theta)
                      |
             Inverse Clarke Transform
                  (a, b, c)
                      |
             Calculate PWM Compare
                   Values
                      |
             Update ePWM Registers
                      |
                Return from ISR
                      |
                 Repeat Cycle
```

## 10. Expected Result

The project generates three-phase PWM signals with a switching frequency of 10 kHz.

The ADC sampling is synchronized with the PWM counter and triggered at the PRD event.

The reference angle is generated at 100 Hz and used together with the user-defined d-axis and q-axis reference values to calculate the three-phase reference signals.

These signals are converted into PWM duty cycles and continuously updated through the ADC interrupt service routine.

### Key Concepts Demonstrated

- Three-phase PWM generation using multiple ePWM modules.
- Up-Down PWM counter operation.
- PWM-triggered ADC conversions using SOCA.
- Synchronized sampling across multiple ADC modules.
- ADC interrupt handling.
- Reference angle generation using a sawtooth signal.
- Inverse Park transformation.
- Inverse Clarke transformation.
- Real-time PWM duty cycle calculation and update.



<p align="center">
 <img src="https://github.com/RpatrikR/C2000-ControlCards/blob/main/docs/images/Example_Images/PWM_3phase.svg" width="1200">
</p>

<p align="center">
 <img src="https://github.com/RpatrikR/C2000-ControlCards/blob/main/docs/images/Example_Images/CPU_ADC_PWM_Timing.svg" width="1200">
</p>


#### 8. Download
- [Complex_Example (.zip)](https://github.com/RpatrikR/C2000-ControlCards/blob/main/examples/ControlCard_ComplexExample.zip)


