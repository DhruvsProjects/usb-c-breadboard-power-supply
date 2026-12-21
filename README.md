# USB-C Breadboard Power Supply

A compact breadboard power module that provides selectable **5 V** and **3.3 V** power for prototyping and embedded systems development. The design uses a USB-C input, a linear voltage regulator, input protection and a common voltage selector for both breadboard power rails.

## 3D views

| Top | Bottom |
| :---: | :---: |
| ![Top view of the PCB](images/top-view.png) | ![Bottom view of the PCB](images/bottom-view.png) |

![Front view of the PCB](images/front-view.png)

## Features

- USB-C 5 V power input with dedicated CC1 and CC2 pull-down resistors
- Switch-selectable nominal 5 V and regulated 3.3 V outputs
- Resettable PTC fuse for input overcurrent protection
- TVS diode for transient suppression
- Ferrite bead and decoupling capacitors for supply filtering
- Master power switch and LED power indicator
- Breadboard-compatible 2.54 mm headers
- Designed with low-cost PCB fabrication and assembly in mind

## Technical specifications

| Parameter | Specification |
| --- | --- |
| Input voltage | 5 V nominal via USB-C |
| Output voltage | 5 V nominal / 3.3 V regulated |
| Voltage selection | Single slide switch for both rails |
| 3.3 V regulator | STMicroelectronics LDL1117S33R |
| Input fuse | 1206L050YR, 500 mA nominal hold current |
| Transient protection | SMF6.0A TVS diode |
| Supply filter | BLM21PG221SN1D ferrite bead |
| USB-C configuration | 5.1 kΩ pull-down on each CC pin |
| Header pitch | 2.54 mm |
| Design software | EasyEDA Pro |

> [!NOTE]
> The 5 V output follows the protected USB input and is not independently regulated. Its actual voltage depends on the USB source, cable and voltage drops across the input path.
>
> The fuse hold current is not a guaranteed continuous output-current rating. Usable current also depends on the source, regulator temperature and other component limits.

## Circuit design

### Schematic

![Circuit schematic](images/Schematic.png)

### Block diagram

```mermaid
flowchart TD
    A[USB-C 5 V input] --> B[PTC fuse]
    B --> D[Ferrite bead]
    B -.-> C[TVS diode to ground]
    D --> E[Master power switch]
    E --> F[5 V supply rail]
    E --> G[3.3 V LDO]
    E --> H[LED indicator]
    F --> I[Voltage selector]
    G --> I
    I --> J[Breadboard power outputs]
```

### USB-C power input

Two 5.1 kΩ pull-down resistors on CC1 and CC2 identify the board as a USB-C power sink. The design uses the default 5 V supply and does not implement USB Power Delivery negotiation.

### Protection and filtering

A resettable PTC fuse provides overcurrent protection. A TVS diode helps suppress transient voltage spikes, while a ferrite bead and bypass capacitors reduce high-frequency supply noise.

### Voltage regulation and selection

The LDL1117S33R linear regulator generates the 3.3 V rail. A slide switch selects either the nominal 5 V supply or the regulated 3.3 V rail and routes the selected voltage to both breadboard outputs. A separate switch controls the board's power.

## Design for manufacturing

Component selection prioritises availability, low assembly cost and ease of hand soldering. Standard passive components and a combination of surface-mount and through-hole parts are used to simplify fabrication and assembly.

## Hardware files

The project is designed in EasyEDA Pro.

<!-- Uncomment these links once the corresponding files are uploaded:
- [EasyEDA project](hardware/breadboard-power-supply.epro)
- [Circuit schematic (PDF)](hardware/schematic.pdf)
- [Gerber files](manufacturing/gerbers.zip)
- [Bill of materials](manufacturing/bom.csv)
- [Component placement list](manufacturing/cpl.csv)
-->

## Testing status

This board has not been tested yet. The specifications above are design targets. Output voltage under load, noise and heating will be measured once the prototype is built.

## License

Licensed under the CERN Open Hardware Licence Version 2 – Permissive (CERN-OHL-P-2.0).

Copyright (c) 2026 DhruvsProjects.

See [LICENSE](LICENSE) for the full licence text.
