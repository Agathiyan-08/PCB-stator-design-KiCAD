Note: This PCB stator design credits goes to Mr.Carl Bugeja

This repository contains the KiCAD design and Gerber files for a 6-pole, 3-phase Brushless DC (BLDC) motor where the stator is integrated directly into the PCB. This design was heavily inspired by the pioneering work of Carl Bugeja.

Technical Specifications:

Layers: 4-layer stackup (utilizing internal layers for continuous spiral traces).

Topology: 6 Poles, 3 Phases.

Design Tool: KiCAD.

<img width="747" height="744" alt="Screenshot 2026-03-11 at 10 11 08 PM" src="https://github.com/user-attachments/assets/2d9e6847-0278-4bb1-9f65-1650ced6dfaf" />
<img width="1241" height="836" alt="MotorF" src="https://github.com/user-attachments/assets/4a76c643-ca36-47bd-9799-7b6842b680d9" />

graph TD
    %% Core MCU
    MCU[<b>STM32H757XIH6</b><br/>Cortex-M7 @ 480MHz<br/>Cortex-M4 @ 240MHz]

    %% Power System
    Power[5V USB / DC Jack] --> Buck[3.3V Buck Regulator]
    Buck --> LDO[1.8V / 1.2V LDOs]
    LDO --> MCU

    %% Multimedia
    MCU --> LTDC[LTDC Interface] --> LCD[40-pin RGB LCD Connector]
    MCU --> SAI[SAI / I2S] --> Codec[Audio Codec WM8960]
    Codec --> Jack[3.5mm Audio Jack]
    MCU --> PDM[Digital Mic Interface] --> Mic[MEMS Microphone]

    %% High Speed Connectivity
    MCU --> RMII[RMII Interface] --> ETH[LAN8742A Ethernet PHY]
    ETH --> RJ45[RJ45 Connector]
    MCU --> ULPI[ULPI Interface] --> USBHS[USB3320 High-Speed PHY]
    USBHS --> USBC[USB-C OTG]

    %% Memory & Storage
    MCU --> FMC[FMC Interface] --> SDRAM[32MB SDRAM Chip]
    MCU --> QSPI[Quad-SPI] --> Flash[16MB QSPI Flash]
    MCU --> SDMMC[SDMMC 4-bit] --> SD[MicroSD Card Slot]

    %% Industrial I/O
    MCU --> FDCAN[Dual CAN FD] --> CAN[Transceivers & Terminals]
    MCU --> SWD[SWD / JTAG] --> Debug[ST-Link Header]
    MCU --> GPIO[GPIO Headers] --> PMOD[PMOD / MikroBus]
