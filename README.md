<!-- Please do not change this logo with link -->

<a target="_blank" href="https://www.microchip.com/" id="top-of-page">
   <picture>
      <source media="(prefers-color-scheme: light)" srcset="images/mchp_logo_light.png" width="350">
      <source media="(prefers-color-scheme: dark)" srcset="images/mchp_logo_dark.png" width="350">
      <img alt="Microchip Technologies Inc." src="https://www.microchip.com/content/experience-fragments/mchp/en_us/site/header/master/_jcr_content/root/responsivegrid/header/logo.coreimg.100.300.png/1605828081463/microchip.png">
   </picture>
</a>

# Self-Capacitance Touch using AVR32LA32 Microcontroller with QT7 XPRO

## Overview
This code example demonstrates self-capacitance touch sensing using the AVR32LA32 microcontroller with the QT7 Xplained Pro extension board.

## Related Documentation
- [AVR32LA32 Curiosity Nano Evaluation Kit (EV24D63A) User Guide](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/UserGuides/AVR32LA32-CNANO-UserGuide-DS50004120.pdf)
- [Curiosity Nano Touch Adapter User Guide](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/UserGuides/40002191A.pdf)
- [QT7 Xplained Pro User Guide](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/UserGuides/QT7XplainedProUserGuide50002725A.pdf)
- [Touch Sensing Online Documentation](https://onlinedocs.microchip.com/oxy/GUID-1B9D4635-2151-4E5D-9BFB-EE9E513397AC-en-US-18/index.html)
- [Capacitive Touch Sensor Design Guide AN2934](https://onlinedocs.microchip.com/oxy/GUID-A8A0085D-58D1-4E41-A07D-B93BFDE11AFE-en-US-4/index.html)

## Software Used
- [MPLAB® Tools for VS Code® v1.2.5](https://www.microchip.com/en-us/tools-resources/develop/mplab-tools-vs-code) or newer
- [MPLAB® XC8 v3.10.0](https://www.microchip.com/en-us/tools-resources/develop/mplab-xc-compilers/xc8) or newer
- [Microchip AVR-Lx_DFP Series Device Support v1.3.46](https://packs.download.microchip.com/) or newer

## Hardware Used
- [AVR32LA32 Curiosity Nano Evaluation Kit (EV24D63A)](https://www.microchip.com/en-us/development-tool/ev24d63a)
- [Curiosity Nano Touch Adapter (AC80T88A)](https://www.microchip.com/en-us/development-tool/AC80T88A)
- [QT7 Xplained Pro Extension Kit (ATQT7-XPRO)](https://www.microchip.com/en-us/development-tool/atqt7-xpro)
- USB Type-C® cable

## Hardware Setup
The AVR32LA32 Curiosity Nano is mounted on the Curiosity Nano Touch Adapter which has extension headers. The QT7 Xplained Pro is connected to an extension header as shown below.

![avr32la32_qt7](./images/avr32la32_qt7.png)

## Software Setup
MPLAB® Tools for VS Code is used to generate software libraries, write code, or debug the application and includes the MPLAB Code Configurator (MCC) to generate drivers and libraries for the MCU, allowing applications to be prototyped quickly and easily.

## Project Configuration
The Touch Configurator Plugin in the MCC is used to set up a touch application. After the plugin is opened, follow the steps to create the desired touch sensors. In this case, configure two buttons and a slider with three segments for the QT7 Xplained Pro. Configure the required parameters and complete the steps required in the important notes.

### Monitoring Touch Data in MPLAB® Data Visualizer
- Go to the **Connections** tab and select the correct COM port. Under the COM port settings section, click the **Gear** icon and set the Baud Rate to __115200__.
- In the Touch section, select the correct COM port from the drop-down list as data source.
- Begin streaming on the COM port first, followed by the Touch section.

## Operation
Once the setup is ready, open the application project in IDE, build the project and program the target board. Touch events are indicated by LEDs on the QT7 XPRO and can also be monitored in the MPLAB® Data Visualizer.

## Summary
This code example describes the step-by-step process for creating a self-capacitance touch application. It demonstrates how to visualize touch events using the LEDs on the QT7 XPRO board and how to monitor touch data with the MPLAB® Data Visualizer. The application setup and configuration are simplified using MCC and the Touch Configurator plugin.