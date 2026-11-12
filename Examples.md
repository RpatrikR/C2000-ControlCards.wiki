# 🧪Examples

This section contains example code and basic software projects designed to help you get started with the **C2000 Control Cards**.

The examples provide a starting point for development and demonstrate basic functionality of the control cards, peripherals, and available interfaces.

## 🔌M.2 Examples (TMS320F28P65x)

Example projects and source code for development using the **M.2 Control Card**.

### 👋**Hello World**
This example blinks the LED on **GPIO200** with period 1s and duty 50%


### Project 01 – LED Blinking Using a Hardware Timer

![GPIO](https://img.shields.io/badge/Peripherals-GPIO-blue)
![Timer](https://img.shields.io/badge/Peripherals-CPU_Timer-orange)
![Interrupt](https://img.shields.io/badge/Mechanism-Interrupt-green)

#### 1. Project Description

The purpose of this project is to demonstrate the configuration of a GPIO digital output and the use of a hardware timer to generate periodic interrupts.

An LED connected to pin **GPIO200** periodically changes its state. The output state is toggled inside the timer interrupt service routine (ISR).

#### 2. Technical Specifications

| Parameter | Value |
|:---|---:|
| Microcontroller | TI C2000 |
| System clock frequency (SYSCLK) | 200 MHz |
| GPIO pin | GPIO200 |
| Peripheral module | CPU Timer |
| Timing mechanism | Interrupt |
| Blinking period | 1 s |
| Duty cycle | 50 % |
| LED ON time | 500 ms |
| LED OFF time | 500 ms |

#### 3. Operating Principle

After microcontroller initialization, GPIO200 is configured as a digital output. The hardware timer is then configured to generate an interrupt every **500 ms**.

Each time the interrupt occurs, the logic level of GPIO200 is toggled, changing the LED state.

##### Timing Diagram

```text
GPIO200

   1  ┌─────────┐         ┌─────────┐
      │         │         │         │
   0  ┘         └─────────┘         └─────────
      0        0.5        1        1.5        2 s

         ON        OFF       ON        OFF

         <--- 500 ms --->
```

- LED ON time: 500 ms
- LED OFF time: 500 ms
- Blinking period: 1 s
- Duty cycle: 50 %

#### 4. Timer Configuration Calculation

With a system clock frequency of 200 MHz, the clock period is:

\[
T_{SYSCLK} = \frac{1}{200 \cdot 10^6} = 5\,ns
\]

The required timer interrupt period is 500 ms. Assuming no additional clock prescaling, the required number of timer clock cycles is:

\[
N = 200 \cdot 10^6 \cdot 0.5
\]

\[
\boxed{N = 100\,000\,000}
\]

Therefore, the timer generates an interrupt after 100 million clock cycles.

#### 5. Initialization Procedure

1. Initialize the microcontroller system clock (SYSCLK = 200 MHz).
2. Configure GPIO200 as a digital output.
3. Set the initial LED state.
4. Configure CPU Timer with a period of 500 ms.
5. Enable the timer interrupt in the PIE and CPU interrupt system.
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

*Note: The example uses the Driverlib API. The actual timer and interrupt configuration depends on the specific C2000 device and project configuration.*

#### 7. Expected Result

The LED connected to GPIO200 blinks periodically with a period of 1 second. The LED remains ON for 500 ms and OFF for 500 ms.

##### Key Concepts Demonstrated

- GPIO digital output configuration.
- CPU Timer configuration.
- Hardware interrupt mechanism.
- Interrupt Service Routine (ISR) implementation.


<p align="center">
 <img src="https://github.com/RpatrikR/C2000-ControlCards/blob/main/docs/images/Example_Images/CpuTimer.svg" width="1200">
</p>

$$ PRD = T_{timer} f_{sysclk} - 1 = 0,5 . 200 . 10^6 - 1 = 99 999 999$$ 

### 👋**Serus Stefan**





