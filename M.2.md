# C2000 M.2 Control Card 

## 📖Overview

High-performance control card with TMS320F28P650SK6 or TMS320F28P650DK6. Card is assembled with HTQFP-100 package

![TopRender](https://github.com/RpatrikR/C2000-ControlCards/blob/main/docs/images/M.2/TopRender.png)

## ✨Features

- 6-Layer PCB
- Custom M.2 interface
- Compact format 2260 (22mm x 60mm)
- 35x GPIO
- 16x Analog inputs
  - On-Board precision **3.0V** reference
  - All analog inputs include a **100 Ω / 1 nF RC low-pass (bucket) filter**.

## ⚡Electrical Characteristics
- Supply voltage **3.3V**
- Digital voltage level: **3.3 V**
- Analog voltage level **3.0V**

## 📋Carrier board requirements

The carrier board **must**:
- Provide a regulated **3.3 V ±5%** power supply
- Be capable of supplying at least **500 mA** @ 3.3V
- Provide sufficient power supply decoupling close to the board connector
- Ensure that the voltage on any analog input **never exceeds 3.3 V (absolute maximum rating)**
- Ensure that all I/O signals remain within the specified operating and absolute maximum ratings
- The carrier board **must provide external pull-up or pull-down resistors** for GPIO signals as required by the application. 
No pull-up or pull-down resistors are provided on the control card.

## ⚠️ Warning

The analog inputs are **not protected** against overvoltage.
- Absolute maximum input voltage: **3.3 V**
- Exceeding this voltage may cause **permanent damage** to the DSP.
- The carrier board **must implement appropriate protection circuitry**

This ControlCard uses the M.2 connector ONLY as a mechanical interface. M.2 communication is NOT supported.

## 🧰Recomended Components

### M.2 Connector
| Component | Manufacturer | Part Number |
|----------|:------------:|-------------|
| M.2 Socket (Key M, 67-pin) | Amphenol | [MDT420M02001](https://www.mouser.sk/en/ProductDetail/Amphenol-FCI/MDT420M02001?qs=lrCDz5EUXIb08Ch1%2FSIr6A%3D%3D) |
| M.2 Socket (Key M, 67-pin) | Lian Xin Technology | [APCI0107-P001A](https://jlcpcb.com/partdetail/Lian_XinTechnology-APCI0107P001A/C7498140)|

### Threaded Standoff
| Component | Manufacturer | Part Number |
|-----------|:------------:|-------------|
|M2 Connector Standoff| Amphenol| [MDT420STD001](https://www.mouser.sk/en/ProductDetail/Amphenol-FCI/MDT420STD001?qs=f0XwdVL6WurAzera5DKYMQ%3D%3D)| MDT275M02001 |


### Programming
| Component | Manufacturer | Part Number |
|-----------|:------------:|-------------|
|Tag-Connect 2050| Tag-Connect|[TC2050-IDC](https://www.tag-connect.com/product/tc2050-idc-tag-connect-2050-idc)|


## 🔧Boot Configuration

The control card includes an **BOOT DIP switch (SW2)** that allows selection of the DSP boot mode.

### DIP Switch Configuration

| SW1 | SW2 |     Boot Mode   | Description |
|:---:|:---:|:---------------:|:-----------:|
| OFF | OFF | Flash / USB     | Boot from internal Flash memory *(default)* |
| OFF | ON  | CAN             | Boot from CAN Interface |
| ON  | OFF | SCI / Wait Boot | SCI Boot |
| ON  | ON  | Parallel IO     | Parallel IO Boot |

## 📌Control Card Pinout

<table>
<tr>
<td valign="top">

### Top Side 

| Pin | Signal | Function | Peripherals |
|:-------------:|:------:|:--------:|:-----------:|
| 1  | GPIO4   | GPIO  | ePWM3A |
| 3  | GPIO3   | GPIO  | ePWM2B |
| 5  | GPIO2   | GPIO  | ePWM2A |
| 7  | GPIO1   | GPIO  | ePWM1B |
| 9  | GPIO0   | GPIO  | ePWM1A |
| 11 | **GND** | Power | 🔵 |
| 13 | **GND** | Power | 🔵 |
| 15 | GPIO86  | GPIO  | - |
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

