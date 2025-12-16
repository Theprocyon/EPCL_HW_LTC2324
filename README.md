# EPCL_HW_LTC2324

Quad-channel simultaneous sampling ADC board (LTC2324). 

- 16bit quad channel, maximum 2MS/s @ 110MHz Clkin, tested at 10MHz Clkin.
- high common-mode voltage analog front-end, diff range is ±5V.
- 1.8V CMOS I/O.

This board is developed for the purpose of fuctional test of FPGA LTC2324 IP.
high frequency clock operation was not considered in the design.

## Block Diagram

| Top level schematic |
|----------|
| ![diagram](docs/R1.0/Diagram.png) |

## PCB

Tested @ 1.6T 2L PCB
without impedance control.

|  Top |  Bottom |
|----------|-------------|
| ![Top](docs/R1.0/3d_top.png) | ![Bottom](docs/R1.0/3d_bot.png) |


## Hardware Specifications

| Feature | Component | Description |
| --- | --- | --- |
| **ADC** | LTC2324 | Quad, 16-bit, Simultaneous Sampling ADC |
| **High CM Amp** | INA149 | High Common-Mode Voltage Difference Amplifier |
| **Diff Driver Amp** | AD8475 | Fully Differential ADC Driver, |
| **Analog Front-End Power** | DCP020515 | 5V to ±15V Isolated DC/DC Converter |
| **Digital Core Power** | 1117-3.3 | 3.3V LDO |
| **Digital IO Power** | 1117-1.8 | 1.8V LDO |
| **VRef** | REF2030 | Dual output voltage reference 3.0V, 1.5V |

## 1. Digital Ports

Digital interface uses standard 2.54mm pitch headers, I/O voltage level is 1.8V

### Control & Clock

| Label | I/O | Description |
| --- | --- | --- |
| `CLKIN` | Input | Master Clock Input |
| `CLKOUT` | Output | Source Synchronous Clock Output |
| `nCNV` | Input | Conversion Start (Active Low) |
| `GND` | - | Digital Ground |

### Data Output

| Label | I/O | Description |
| --- | --- | --- |
| `SDO 1-4` | Output | Serial Data Output Channel 1-4 |

## 2. Analog Ports

Analog input signals are interfaced via SMA connectors.

| Specification | Value | Note |
| --- | --- | --- |
| **Connector** | SMA (Female) | 4 Channels (CH.1 - CH.4) |
| **Input Type** | Differential | High Common-Mode support via INA149 |

## 3. Power Supply

5V DC 

