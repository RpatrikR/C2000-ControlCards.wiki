# C2000 M.2 Control Card 

## 📖 Overview

High-performance control card with TMS320F28P650SK6 or TMS320F28P650DK6. Card is assembled with HTQFP-100 package
<div align="center">

**!! WARNING !!**

**This ControlCard uses the M.2 connector ONLY as a mechanical interface. M.2 communication is NOT supported.**
</div>

<p align="center">
 <img src="https://github.com/RpatrikR/C2000-ControlCards/blob/main/docs/images/M.2/TopRender.png" width="1200">
</p>

## 3D overview

<p align="center">
  <img src="https://raw.githubusercontent.com/RpatrikR/C2000-ControlCards/main/docs/images/M.2/Animation.gif" width="800">
</p>

## ✨ Features

- 6-Layer PCB
- Custom M.2 interface
- Compact format 2260 (22mm x 60mm)
- 35x GPIO
- 15x Analog inputs
  - On-Board precision **3.0V 0.1%** reference
  - All analog inputs include a **100 Ω / 1 nF RC low-pass (bucket) filter**.
- On Board Status(STS) LED on GPIO200
- Programming
  - JTAG  (IEEE Standard 1149.1-1990) -> Top TC2050 connector
  - cJTAG (IEEE Standard 1149.7-2009) -> Bottom pogo pins

## 🎯 Possible applications
- Power electronics control
- Motor control
- Digital power converters
- Grid-connected converters
- Battery storage systems
- HIL / real-time simmulations
- Rapid control prototyping
- Research and education


## ⚡Electrical Characteristics
- Supply voltage **3.3V**
- Digital voltage level: **3.3 V**
- Analog voltage level **3.0V**

## 📋Carrier board requirements

The carrier board **must**:
- Provide a regulated **3.3 V ±2%** power supply
- Be capable of supplying at least **500 mA** @ 3.3V
- Provide sufficient power supply decoupling close to the board connector
- Ensure that the voltage on any analog input **never exceeds 3.3 V (absolute maximum rating)**
- Ensure that all I/O signals remain within the specified operating and absolute maximum ratings
- Buffer the REF_3V0 signal from the Control Board before using it as a reference for other circuits.
- The carrier board **must provide external pull-up or pull-down resistors** for GPIO signals as required by the application. 
No pull-up or pull-down resistors are provided on the control card.

## ⚠️ Warning

The analog inputs are **not protected** against overvoltage.
- Absolute maximum input voltage: **3.3 V**
- Exceeding this voltage may cause **permanent damage** to the DSP.
- The carrier board **must implement appropriate protection circuitry**

## 🧰 Recommended Components

### M.2 Connector
| Component | Manufacturer | Part Number |
|:----------:|:------------:|:-------------:|
| M.2 Socket (Key M, 75-pin) | Amphenol | [MDT420M02001](https://www.mouser.sk/en/ProductDetail/Amphenol-FCI/MDT420M02001?qs=lrCDz5EUXIb08Ch1%2FSIr6A%3D%3D) |
| M.2 Socket (Key M, 75-pin) | Lian Xin Technology | [APCI0107-P001A](https://jlcpcb.com/partdetail/Lian_XinTechnology-APCI0107P001A/C7498140)|

### Threaded Standoff
| Component | Manufacturer | Part Number |
|:-----------:|:------------:|:-------------:|
|M2 Connector Standoff| Amphenol| [MDT420STD001](https://www.mouser.sk/en/ProductDetail/Amphenol-FCI/MDT420STD001?qs=f0XwdVL6WurAzera5DKYMQ%3D%3D)| MDT275M02001 |


### Programming
| Method | Component | Manufacturer | Part Number |
|:--------:|:-----------:|:------------:|:-------------:|
| JTAG  |Tag-Connect 2050| Tag-Connect |[TC2050-IDC](https://www.tag-connect.com/product/tc2050-idc-tag-connect-2050-idc)|
| cJTAG | Pogo 3mm SMD | YIYUAN | [C5221287](https://jlcpcb.com/partdetail/YIYUAN-YTC1P_201001/C5221287)|


## 🔧Boot Configuration

The control card includes an **BOOT DIP switch (SW2)** that allows selection of the DSP boot mode.

### DIP Switch Configuration

|  1  |  2  |     Boot Mode   | Description |
|:---:|:---:|:---------------:|:-----------:|
| OFF | OFF | Flash / USB     | Boot from internal Flash memory *(default)* |
| OFF | ON  | CAN             | Boot from CAN Interface |
| ON  | OFF | SCI / Wait Boot | SCI Boot |
| ON  | ON  | Parallel IO     | Parallel IO Boot |

## 📌Control Card Pinout

### Interactive Pinout

Explore the connector using the interactive pinout. Hover over individual contacts to display signal information and click a contact to view detailed information.

<p align="center">
  <a href="https://rpatrikr.github.io/C2000-ControlCards" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/OPEN-INTERACTIVE%20PINOUT-2ea44f?style=for-the-badge&logo=github" alt="Open Interactive Pinout">
  </a>
</p>

<p align="center">
  <em>Interactive M.2 connector pinout – P650xK6</em>
</p>

### Simplified Pinout


Refer to Datasheet for alternative pin functions

<table>
<tr>
<td valign="top">

Top Side 

| Pin | Signal | Function | Peripherals |
|:-------------:|:------:|:--------:|:-----------:|
| 1  | GPIO4   | GPIO  | ePWM3A |
| 3  | GPIO3   | GPIO  | ePWM2B |
| 5  | GPIO2   | GPIO  | ePWM2A |
| 7  | GPIO1   | GPIO  | ePWM1B |
| 9  | GPIO0   | GPIO  | ePWM1A |
| 11 | **GND** | Power | 🔵 |
| 13 | **GND** | Power | 🔵 |
| 15 | rev1.0 -> GPIO86 <br> rev1.1 -> GPIO90 | GPIO  | - |
| 17 | GPIO85  | GPIO  | ePWM13A |
| 19 | GPIO25  | GPIO  | - |
| 21 | GPIO80  | GPIO  | - |
| 23 | GPIO78  | GPIO  | - |
| 25 | GPIO73  | GPIO  | - |
| 27 | GPIO71  | GPIO  | SCIB_Rx |
| 29 | GPIO70  | GPIO  | SCIB_Tx |
| 31 | GPIO47  | GPIO  | - |
| 33 | GPIO42  | GPIO  | I2CA_SDA |
| 35 | GPIO69  | GPIO  | - |
| 37 | GPIO43  | GPIO  | I2CA_SCL |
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

Bottom Side

| Pin | Signal | Function | Peripherals |
|:-------------:|:------:|:--------:|:-----------:|
| 2  | GPIO10  | GPIO  | ePWM6A |
| 4  | GPIO11  | GPIO  | ePWM6B |
| 6  | GPIO12  | GPIO  | ePWM7A |
| 8  | GPIO13  | GPIO  | ePWM7B |
| 10 | GPIO14  | GPIO  | ePWM8A |
| 12 | GPIO15  | GPIO  | ePWM8B |
| 14 | **GND** | Power | 🔵 |
| 16 | GPIO92  | GPIO  | I2CA_SCL |
| 18 | GPIO91  | GPIO  | I2CA_SDA |
| 20 | GPIO61  | GPIO  | - |
| 22 | GPIO62  | GPIO  | eQEP_3A |
| 24 | GPIO63  | GPIO  | eQEP_3B |
| 26 | GPIO64  | GPIO  | eQEP_3S |
| 28 | GPIO65  | GPIO  | eQEP_3I |
| 30 | GPIO66  | GPIO  | - |
| 32 | GPIO60  | GPIO  | - |
| 34 | GPIO59  | GPIO  | CANA_TX |
| 36 | GPIO58  | GPIO  | CANA_RX |
| 38 | GPIO41  | GPIO  | - |
| 40 | **GND** | Power | 🔵 |
| 42 | REF_3V0 | OUT  | VREF |
| 44 | C6 | AIN  | ADC |
| 46 | C5 | AIN  | ADC |
| 48 | C4  | AIN  | ADC |
| 50 | A3  | AIN  | ADC |
| 52 | A2  | AIN  | ADC |
| 54 | A1  | AIN  | ADC |
| 56 | A0/DACA | AIN  | ADC / DAC |
| 58 | **GND** | Power | 🔵 |
| **KEY** | - | Connector key | - |
| 68 | **GND** | Power | 🔵 |
| 70 | **GND** | Power | 🔵 |
| 72 | **GND** | Power | 🔵 |
| 74 | **GND** | Power | 🔵 |
</td>
</tr>
</table>

## 💻 Programming
M.2 Control card can be programmed using JTAG or cJTAG interface, according the target application.
- JTAG programming (IEEE Standard 1149.1-1990)
  - This interface is using TC2050 connector at the top of the PCB
  - Sufficient space above the PCB must be provided to accomodate the TC2050 pogo connector

- cJTAG Programming (IEEE Standard 1149.7-2009)
  - SMD pogo pins must be added to the carrier board to establish contact with the pads on the bottom side of the M.2 Control Card
  - Four SMD pogo pins are required for cJTAG interface (3V3 , GND , TMS , TCK)
  - Two additinal SMD pogo pins can be used as UART (GPIO86 -> SCIB_TX and GPIO87 -> SCIB_RX)


<p align="center">
  <img src="https://github.com/RpatrikR/C2000-ControlCards/blob/main/docs/images/M.2/BottomRender.png" width="600">
</p>




## 🏷️ Releases & Errata
This section contains hardware revisions, known issues, and design changes.

### Hardware Revision v1.0
- Release Date: 1.9.2026
- PCB finish: OSP
- Limitations: Not intended for repeated M.2 insertion cycles
- Future revision: ENIG finish planned

### Hardware Revision v1.1
- Release Date: ?
- Added cJTAG and SCIB pads on the bottom of the Control Card
- GPIO86 swapped for GPIO90 on the M.2 Connector

## 🛠️ Development

### 🔌C2000 M.2 Test Carrier Board for P650xK6

<div align="center">

**General-purpose development & breakout board**

</div>

<p align="center">
 <img src="https://github.com/RpatrikR/C2000-ControlCards/blob/main/docs/images/Carriers/M.2_P650xK6/TopRender.png" width="900">
</p>

3D overview

<p align="center">
  <img src="https://github.com/RpatrikR/C2000-ControlCards/blob/main/docs/images/Carriers/M.2_P650xK6/Animation.gif" width="800">
</p>

The C2000 M.2 Test Carrier Board is a development and testing carrier board for the P650xK6 M.2 Control Card. It provides direct access to the Control Card I/O through standard 2.54 mm pin headers, allowing the P650xK6 to be easily connected to external hardware and test equipment.

Main features:

- M.2 interface for the P650xK6 Control Card
- Breakout of GPIO and peripheral signals
- Standard 2.54 mm pin headers
- 3.3 V and GND connections
- Access to the Control Card interfaces for development and testing
- Intended for firmware development, hardware testing and prototyping

### 🔄 C2000 M.2 RTBOX Interface Adapter for P650xK6

<div align="center">

**Dedicated RT Box interface adapter**

</div>

<p align="center">
 <img src="https://github.com/RpatrikR/C2000-ControlCards/blob/main/docs/images/Carriers/M.2_P650xK6_RTBOX/TopRender.png" width="900">
</p>

3D Overview

<p align="center">
  <img src="https://github.com/RpatrikR/C2000-ControlCards/blob/main/docs/images/Carriers/M.2_P650xK6_RTBOX/Animation.gif" width="800">
</p>

The RT Box M.2 Adapter Board is an interface board designed to connect the P650xK6 M.2 Control Card to the RT Box LaunchPad Interface. It converts the M.2 connector signals of the Control Card into a standard header interface compatible with the RT Box hardware, providing direct access to the Control Card I/O for development and testing. Additionally, the board integrates an XDS110 programmer and debugger, enabling direct programming and debugging of the M.2 Control Card without requiring an external JTAG programmer.

Main features:

- M.2 interface for the P650xK6 Control Card
- Signal breakout from the M.2 interface to standard pin headers
- Header layout compatible with the RT Box LaunchPad Interface
- Direct access to GPIO and peripheral signals
- 3.3 V and GND connections
- Enables connection of the P650xK6 Control Card to RT Box hardware
- Intended for firmware development, hardware testing and prototyping
- Integrated XDS110 programmer and debugger
- If the M.2 Control Card is not populated, the board can be used as a standalone XDS110 programmer and debugger

Notice:

- When programming the M.2 Control Card using the onboard XDS110, the cJTAG interface must be selected in Code Composer Studio


Interactive Pinout:

Explore the connector using the interactive pinout. Hover over individual contacts to display signal information and click a contact to view detailed information.

<p align="center">
  <a href="https://rpatrikr.github.io/C2000-ControlCards/plexim/" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/OPEN-INTERACTIVE%20PINOUT-2ea44f?style=for-the-badge&logo=github" alt="Open Interactive Pinout">
  </a>
</p>

<p align="center">
  <em>Interactive RTBOX pinout - P650xK6</em>
</p>

Pin Mapping:

<table>
<tr>
<td valign="top">

Analog Section

| ANI | RTBOX | Function |
|:-------------:|:------:|:--------:|
| A0  | AO7  | - |
| A1  | AO6  | - |
| A2  | AO5  | - |
| A3  | AO4  | - |
| C4  | AO3  | - |
| C5  | AO2  | - |
| C6  | AO1  | - |
| A11 | AO8  | - |
| A10 | AO9  | - |
| A6  | AO10 | - |
| B7  | AO11 | - |
| B6  | AO12 | - |
| B1  | AO13 | - |
| A15 | AO14 | - |
| A14 | AO15 | - |

</td>
<td width="40"></td>
<td valign="top">

Digital Section

| GPIO | RTBOX | Function |
|:-------------:|:------:|:--------:|
| GPIO0  | DI20 | ePWM1A  |
| GPIO1  | DI19 | ePWM1B  |
| GPIO2  | DI18 | ePWM2A  |
| GPIO3  | DI17 | ePWM2B  |
| GPIO4  | DI16 | ePWM3A  |
| GPIO10 | DI5  | ePWM6A  |
| GPIO11 | DI4  | ePWM6B  |
| GPIO12 | DI3  | ePWM7A  |
| GPIO13 | DI2  | ePWM7B  |
| GPIO14 | DI1  | ePWM8A  |
| GPIO15 | DI0  | ePWM8B  |
| GPIO92 | DI6  | - |
| GPIO91 | DI7  | - |
| M.2 rev 1.0 -> GPIO86 <br> M.2 rev 1.1 -> GPIO90 | DI21 | - |
| GPIO85 | DI22 | - |
| GPIO25 | DI23 | - |
| GPIO60 | DI24 | - |
| GPIO59 | DI25 | - |
| GPIO58 | DI26 | - |
| GPIO61 | DI27 | - |
| GPIO41 | DO0  | - |
| GPIO62 | DO3  | eQEP_3A |
| GPIO63 | DO7  | eQEP_3B |
| GPIO64 | DO5  | eQEP_3S |
| GPIO65 | DO4  | eQEP_3I |
| GPIO43 | DO16 | - |
| GPIO69 | DO17 | - |
| GPIO42 | DO18 | - |
| GPIO80 | DO19 | - |
| GPIO78 | DO20 | - |
| GPIO73 | DO21 | - |
| GPIO71 | DO22 | - |
| GPIO70 | DO23 | - |
| GPIO47 | DO24 | - |

</td>
</tr>
</table>





