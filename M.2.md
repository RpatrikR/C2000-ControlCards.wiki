# C2000 M.2 Control Card 

## Overview

High-performance control card with TMS320F28P650SK6 or TMS320F28P650DK6

Card is assembled with HTQFP-100 package (PZP)

![TopRender](https://github.com/RpatrikR/C2000-ControlCards/blob/92042d4839be1e77dfad062706f6abd811e85ab9/docs/images/M.2/TopRender.png)

## Features

- 6-Layer PCB
- Custom M.2 interface
- Compact format 2260

## Pinout

<table>
<tr>
<td valign="top">

### Top Side 

| Connector Pin | Signal | Function | Peripherals |
|:-------------:|:------:|:--------:|:-----------:|
| 1  | GPIO4   | GPIO  | ePWM3A |
| 3  | GPIO3   | GPIO  | ePWM2B |
| 5  | GPIO2   | GPIO  | ePWM2A |
| 7  | GPIO1   | GPIO  | ePWM1B |
| 9  | GPIO0   | GPIO  | ePWM1A |
| 11 | **GND** | Power | - |
| 13 | **GND** | Power | - |
| 15 | GPIO86  | GPIO  | ePWM13B |
| 15 | GPIO86  | GPIO  | ePWM13B |
| 15 | GPIO86  | GPIO  | ePWM13B |
| 15 | GPIO86  | GPIO  | ePWM13B |

</td>

<td width="40"></td>

<td valign="top">

### Bottom Side

| Connector Pin | DSP Pin | Function |
|:-------------:|---------|----------|
| B1 | 5V |
| B2 | GND |
| B3 | CAN_TX |

</td>
</tr>
</table>

