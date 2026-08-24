# C2000 PCIe x16 Control Card

## 📖Overview

High-performance control card with TMS320F28P650SK6 or TMS320F28P650DK6. Card is assembled with HTQFP-100 package.

![TopRender](https://github.com/RpatrikR/C2000-ControlCards/blob/main/docs/images/PCIe-x16/TopRender.png)


## ✨Features

- 6-Layer PCB
- Custom PCIe x16 interface
- Compact size (84.5mm x 42.5mm)
- 42x GPIO
- 24x Analog inputs
  - Onboard precision **3.0V** reference
  - All analog inputs include a **100 Ω / 1 nF RC low-pass (bucket) filter**.
- On-board power supply for DSP and peripherals.
  - Input voltage **6 - 15V**
- Auxiliary power outputs available on the connector:
  - **3.3 V / 200 mA**
  - **5.0 V / 200 mA**
- 11x Dedicated ePWM-only outputs
  - Buffered outputs
  - Selectable output voltage (3V3 or 5V)
- Onboard CANBug support

## ⚡Electrical Characteristics
- Supply voltage **6 - 15V**
- Logic voltage level: **3.3 V**
- Analog voltage level **3.0V**

## 📋Carrier board requirements
- Provide power supply in range of **6 - 15V**
- Be capable of supplying at least **3W**
- Provide sufficient power supply decoupling close to the board connector
- Ensure that the voltage on any analog input **never exceeds 3.3 V (absolute maximum rating)**
- Ensure that all I/O signals remain within the specified operating and absolute maximum ratings
- The carrier board must provide external pull-up or pull-down resistors for GPIO signals as required by the application. No pull-up or pull-down resistors are provided on the control card.

## ⚠️ Warning

The analog inputs are **not protected** against overvoltage.
- Absolute maximum input voltage: **3.3 V**
- Exceeding this voltage may cause **permanent damage** to the DSP.
- The carrier board **must implement appropriate protection circuitry**

The following GPIOs are intended for output only. The carrier board must not drive these pins externally:
- GPIO0 through GPIO4
- GPIO10 through GPIO15

This ControlCard uses the PCIe x16 connector ONLY as a mechanical interface. PCI Express communication is NOT supported.

## 🧰Recomended Components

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

Refer to Datasheet for alternative pin functions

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
| B10 | **GND** | Power  | 🔵 |
| B11 | xRSn | Reset  | 🟡 |
| B12 | **GND** | Power  | 🔵 |
| B13 | GPIO0  | Output  | 🟨ePWM1A |
| B14 | GPIO1  | Output  | 🟨ePWM1B |
| B15 | GPIO2  | Output  | 🟨ePWM2A |
| B16 | GPIO3  | Output  | 🟨ePWM2B |
| B17 | **GND** | Power  | 🔵 |
| B18 | NC | Reserved | - |
| B19 | NC | Reserved | - |
| B20 | GPIO10 | Output  | 🟨ePWM6A |
| B21 | GPIO11 | Output  | 🟨ePWM6B |
| B22 | **GND** | Power  | 🔵 |
| B23 | GPIO46  | GPIO  | - |
| B24 | GPIO25  | GPIO  | - |
| B25 | GPIO80  | GPIO  | - |
| B26 | GPIO73  | GPIO  | - |
| B27 | **GND** | Power  | 🔵 |
| B28 | GPIO78  | GPIO  | - |
| B29 | GPIO90  | GPIO  | - |
| B30 | GPIO91  | GPIO  | I2CA_SDA |
| B31 | GPIO92  | GPIO  | I2CA_SCL |
| B32 | **GND** | Power  | 🔵 |
| B33 | GPIO60  | GPIO  | - |
| B34 | GPIO61  | GPIO  | - |
| B35 | GPIO59  | GPIO  | CANA_TX |
| B36 | GPIO58  | GPIO  | CANA_RX |
| B37 | GPIO41  | GPIO  | - |
| B38 | GPIO30  | GPIO  | - |
| B39 | GPIO35  | GPIO  | - |
| B40 | GPIO34  | GPIO  | - |
| B41 | **GND** | Power  | 🔵 |
| B42 | NC | Reserved | - |
| B43 | NC | Reserved | - |
| B44 | NC | Reserved | - |
| B45 | NC | Reserved | - |
| B46 | NC | Reserved | - |
| B47 | NC | Reserved | - |
| B48 | NC | Reserved | - |
| B49 | NC | Reserved | - |
| B50 | **GND** | Power  | 🔵 |
| B51 | **GND** | Power  | 🔵 |
| B52 | C0 | AIN  | ADC |
| B53 | C1 | AIN  | ADC |
| B54 | C6 | AIN  | ADC |
| B55 | C5 | AIN  | ADC |
| B56 | C4 | AIN  | ADC |
| B57 | C3 | AIN  | ADC |
| B58 | C2 | AIN  | ADC |
| B59 | A0 | AIN  | ADC |
| B60 | **GND** | Power  | 🔵 |
| B61 | B6 | AIN  | ADC |
| B62 | B2 | AIN  | ADC |
| B63 | B7 | AIN  | ADC |
| B64 | B3 | AIN  | ADC |
| B65 | A6 | AIN  | ADC |
| B66 | A10| AIN  | ADC |
| B67 | NC | Reserved  | - |
| B68 | A11| AIN  | ADC |
| B69 | **GND** | Power  | 🔵 |
| B70 | **GND** | Power  | 🔵 |
| B71 | NC | Reserved | - |
| B72 | NC | Reserved | - |
| B73 | NC | Reserved | - |
| B74 | NC | Reserved | - |
| B75 | NC | Reserved | - |
| B76 | NC | Reserved | - |
| B77 | NC | Reserved | - |
| B78 | NC | Reserved | - |
| B79 | NC | Reserved | - |
| B80 | NC | Reserved | - |
| B81 | NC | Reserved | - |
| B82 | NC | Reserved | - |

</td>

<td width="40"></td>

<td valign="top">

### Back Side (A)

| Pin | Signal | Function | Peripherals |
|:-------------:|:------:|:--------:|:-----------:|
| A1  | **3V3 OUT** | Power Out  | 🟢 |
| A2  | **3V3 OUT** | Power Out  | 🟢 |
| A3  | **GND** | Power  | 🔵 |
| A4  | **GND** | Power  | 🔵 |
| A5  | **Supply**  | Power In | 🔴 |
| A6  | **Supply**  | Power In | 🔴 |
| A7  | **GND** | Power  | 🔵 |
| A8  | **5V OUT**  | Power Out  | 🟢 |
| A9  | **5V OUT**  | Power Out  | 🟢 |
| A10 | **GND** | Power  | 🔵 |
| A11 | **GND** | Power  | 🔵 |
| A12 | **GND** | Power  | 🔵 |
| A13 | GPIO4  | Output  | 🟨ePWM3A |
| A14 | NC | Reserved | - |
| A15 | NC | Reserved | - |
| A16 | NC | Reserved | - |
| A17 | **GND** | Power  | 🔵 |
| A18 | GPIO12 | Output  | 🟨ePWM7A |
| A19 | GPIO13 | Output  | 🟨ePWM7B |
| A20 | GPIO14 | Output  | 🟨ePWM8A |
| A21 | GPIO15 | Output  | 🟨ePWM8B |
| A22 | **GND** | Power  | 🔵 |
| A23 | GPIO43  | GPIO  | - |
| A24 | GPIO69  | GPIO  | - |
| A25 | GPIO70  | GPIO  | SCIB_Tx |
| A26 | GPIO71  | GPIO  | SCIB_Rx |
| A27 | **GND** | Power  | 🔵 |
| A28 | GPIO89  | GPIO  | - |
| A29 | GPIO87  | GPIO  | - |
| A30 | GPIO86  | GPIO  | ePWM13B |
| A31 | GPIO85  | GPIO  | ePWM13A |
| A32 | **GND** | Power  | 🔵 |
| A33 | GPIO42  | GPIO  | - |
| A34 | GPIO47  | GPIO  | - |
| A35 | GPIO66  | GPIO  | - |
| A36 | GPIO65  | GPIO  | eQEP_3I |
| A37 | GPIO64  | GPIO  | eQEP_3S |
| A38 | GPIO63  | GPIO  | eQEP_3B |
| A39 | GPIO62  | GPIO  | eQEP_3A |
| A40 | NC | Reserved | - |
| A41 | **GND** | Power  | 🔵 |
| A42 | NC | Reserved | - |
| A43 | NC | Reserved | - |
| A44 | NC | Reserved | - |
| A45 | NC | Reserved | - |
| A46 | NC | Reserved | - |
| A47 | NC | Reserved | - |
| A48 | NC | Reserved | - |
| A49 | NC | Reserved | - |
| A50 | **GND** | Power  | 🔵 |
| A51 | **GND** | Power  | 🔵 |
| A52 | A5 | AIN  | ADC |
| A53 | A4 | AIN  | ADC |
| A54 | A3 | AIN  | ADC |
| A55 | A2 | AIN  | ADC |
| A56 | A1 | AIN  | ADC |
| A57 | A14/B14/C14 | AIN  | ADC |
| A58 | A15/B15/C15 | AIN  | ADC |
| A59 | B1/DACC | AIN  | ADC |
| A60 | **GND** | Power  | 🔵 |
| A61 | REF_3V0 | OUT  | VREF |
| A62 | NC | Reserved  | - |
| A63 | NC | Reserved  | - |
| A64 | NC | Reserved  | - |
| A65 | NC | Reserved  | - |
| A66 | NC | Reserved  | - |
| A67 | NC | Reserved  | - |
| A68 | NC | Reserved  | - |
| A69 | **GND** | Power  | 🔵 |
| A70 | **GND** | Power  | 🔵 |
| A71 | NC | Reserved | - |
| A72 | NC | Reserved | - |
| A73 | NC | Reserved | - |
| A74 | NC | Reserved | - |
| A75 | NC | Reserved | - |
| A76 | NC | Reserved | - |
| A77 | NC | Reserved | - |
| A78 | NC | Reserved | - |
| A79 | NC | Reserved | - |
| A80 | NC | Reserved | - |
| A81 | NC | Reserved | - |
| A82 | NC | Reserved | - |

</td>
</tr>
</table>

# 🏷️ Releases & Errata
This section contains hardware revisions, known issues, and design changes.

## Hardware Revision v1.0
- Release Date: 3.8.2026
- Known issues
   - None yet
- Known limitations
   - Support for 16-bit ADC mode is not guaranteed

 
