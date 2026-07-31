# C2000 PCIe x16 Control Card

## Overview

High-performance control card with TMS320F28P650SK6 or TMS320F28P650DK6

Card is assembled with HTQFP-100 package (PZP)

![TopRender](https://github.com/RpatrikR/C2000-ControlCards/blob/92042d4839be1e77dfad062706f6abd811e85ab9/docs/images/PCIe-x16/TopRender.png)



## Features

- 6-Layer PCB
- Custom PCIe x16 interface
- Compact size (84.5mm x 42.5mm)
- 42x GPIO
- 24x Analog inputs
  - On-Board precision **3.0V** reference
  - All analog inputs include a **100 Ω / 1 nF RC low-pass (bucket) filter**.
- On-board power supply for DSP and peripherals.
  - Input voltage **6 - 15V**
- Auxiliary power outputs available on the connector:
  - **3.3 V / 200 mA**
  - **5.0 V / 200 mA**

## Electrical Characteristics
- Supply voltage **6 - 15V**
- Logic voltage level: **3.3 V**
- Analog voltage level **3.0V**

## Carrier board requirements
- Provide power supply in range of **6 - 15V**
- Be capable of supplying at least **3W**
- Provide sufficient power supply decoupling close to the board connector
- Ensure that the voltage on any analog input **never exceeds 3.3 V (absolute maximum rating)**
- Ensure that all I/O signals remain within the specified operating and absolute maximum ratings

## ⚠️ Warning

The analog inputs are **not protected** against overvoltage.
- Absolute maximum input voltage: **3.3 V**
- Exceeding this voltage may cause **permanent damage** to the DSP.
- The carrier board **must implement appropriate protection circuitry**

## Control Card Pinout

<table>
<tr>
<td valign="top">

### Front Side (B)

| Pin | Signal | Function | Peripherals |
|:-------------:|:------:|:--------:|:-----------:|
| B1  | **3V3 OUT** | Power Out  | 🟢 |
| B2  | **3V3 OUT** | Power Out  | 🟢 |
| B3  | **GND** | Power  | 🔵 |
| B4  | **GND** | Power  | 🔵 |
| B5  | **Supply**  | Power In | 🔴 |
| B6  | **Supply**  | Power In | 🔴 |
| B7  | **GND** | Power  | 🔵 |
| B8  | **5V OUT**  | Power Out  | 🟢 |
| B9  | **5V OUT**  | Power Out  | 🟢 |
| B7  | **GND** | Power  | 🔵 |
| B7  | **GND** | Power  | 🔵 |
| B7  | **GND** | Power  | 🔵 |
| 17 | GPIO85  | GPIO  | - |
| 19 | GPIO25  | GPIO  | - |
| 21 | GPIO80  | GPIO  | - |
| 23 | GPIO78  | GPIO  | - |
| 25 | GPIO73  | GPIO  | - |
| 27 | GPIO71  | GPIO  | - |
| 29 | GPIO70  | GPIO  | - |
| 31 | GPIO47  | GPIO  | - |
| 33 | GPIO42  | GPIO  | - |
| 35 | GPIO69  | GPIO  | - |
| 37 | GPIO43  | GPIO  | - |
| 39 | **GND** | Power | 🔵 |
| 41 | A14/B14/C14 | AIN  | ADC |
| 43 | A15/B15/C15 | AIN  | ADC |
| 45 | B1/DACC | AIN  | ADC / DAC |
| 47 | B6  | AIN  | ADC |
| 49 | B7  | AIN  | ADC |
| 51 | A6  | AIN  | ADC |
| 53 | A10 | AIN  | ADC |
| 55 | A11 | AIN  | ADC |
| 57 | **GND** | Power | 🔵 |
| **KEY** | - | Connector key | - |
| 67 | XRSn | Reset | 🟡 |
| 69 | **3V3** | Power | 🔴 |
| 71 | **3V3** | Power | 🔴 |
| 73 | **3V3** | Power | 🔴 |
| 75 | **3V3** | Power | 🔴 |



</td>

<td width="40"></td>

<td valign="top">

### Bottom Side

| Pin | Signal | Function | Peripherals |
|:-------------:|:------:|:--------:|:-----------:|
| 2  | GPIO10  | GPIO  | ePWM6A |
| 4  | GPIO11  | GPIO  | ePWM6B |
| 6  | GPIO12  | GPIO  | ePWM7A |
| 8  | GPIO13  | GPIO  | ePWM7B |
| 10 | GPIO14  | GPIO  | ePWM8A |
| 12 | GPIO15  | GPIO  | ePWM8B |
| 14 | **GND** | Power | 🔵 |
| 16 | GPIO92  | GPIO  | - |
| 18 | GPIO91  | GPIO  | - |
| 20 | GPIO61  | GPIO  | - |
| 22 | GPIO62  | GPIO  | - |
| 24 | GPIO63  | GPIO  | - |
| 26 | GPIO64  | GPIO  | - |
| 28 | GPIO65  | GPIO  | - |
| 30 | GPIO66  | GPIO  | - |
| 32 | GPIO60  | GPIO  | - |
| 34 | GPIO59  | GPIO  | - |
| 36 | GPIO58  | GPIO  | - |
| 38 | GPIO41  | GPIO  | - |
| 40 | **GND** | Power | 🔵 |
| 42 | C1 | AIN  | ADC |
| 44 | C6 | AIN  | ADC |
| 46 | C5 | AIN  | ADC |
| 48 | C4  | AIN  | ADC |
| 50 | A3  | AIN  | ADC |
| 52 | A2  | AIN  | ADC |
| 54 | A1  | AIN  | ADC / DAC |
| 56 | A0/DACA | AIN  | ADC |
| 58 | **GND** | Power | 🔵 |
| **KEY** | - | Connector key | - |
| 68 | **GND** | Power | 🔵 |
| 70 | **GND** | Power | 🔵 |
| 72 | **GND** | Power | 🔵 |
| 74 | **GND** | Power | 🔵 |

</td>
</tr>
</table>


 
