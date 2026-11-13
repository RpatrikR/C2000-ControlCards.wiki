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






### 👋Project 02 – 3-phase PWM + ADC + Transformations
![GPIO](https://img.shields.io/badge/Peripherals-GPIO-blue)
![Timer](https://img.shields.io/badge/Peripherals-CPU_Timer-orange)
![PWM](https://img.shields.io/badge/Peripherals-ePWM-red)
![ADC](https://img.shields.io/badge/Peripherals-ADC-yellow)
![Interrupt](https://img.shields.io/badge/Mechanism-Interrupt-green)

<p align="center">
 <img src="https://github.com/RpatrikR/C2000-ControlCards/blob/main/docs/images/Example_Images/PWM_3phase.svg" width="1200">
</p>

<p align="center">
 <img src="https://github.com/RpatrikR/C2000-ControlCards/blob/main/docs/images/Example_Images/CPU_ADC_PWM_Timing.svg" width="1200">
</p>


#### 8. Download
- [Complex_Example (.zip)](https://github.com/RpatrikR/C2000-ControlCards/blob/main/examples/ControlCard_ComplexExample.zip)


