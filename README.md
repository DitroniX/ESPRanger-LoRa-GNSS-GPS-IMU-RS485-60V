# ESPRanger, LoRa GNSS-GPS IMU RS485 Wide Operating Voltage 5-60V SDK

<!-- ditronix-project-overview -->
ESPRanger combines ESP32-C6, LoRa, GNSS and motion sensing in a compact board for tracking, telemetry and remote sensor projects.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/espranger/) · [Code docs](https://docs.ditronix.net/code/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/) · [FAQ](https://docs.ditronix.net/projects/espranger/FAQ) · [Board devices](https://docs.ditronix.net/projects/espranger/Board-Devices-and-Functions) · [Board updates](https://docs.ditronix.net/projects/espranger/Updates) · [Discussions](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Processor | Espressif ESP32-C6. |
| Radio | SX1262 LoRa module; select the appropriate regional configuration. |
| Position and motion | GNSS location and IMU motion sensing. |
| Interfaces | RS-485 and expansion connections. |
| Power and format | 5–60 V DC input in a Pi Zero-sized board. |
<!-- /ditronix-project-at-a-glance -->

**Supporting STEM Electronic Internet of Things & Home Automation Technology for Smart Energy Monitoring**




## What is the ESPRanger?

**ESPRanger** is a compact, feature rich, SDK board with a range of IoT technologies.
* Espressif ESP32-C6 MCU
* GNSS GPS
* Accelerometer
* LoRa (Semtech SX1262), module covering 850 MHz through to 930 MHz
* RS485 Interface
* Can be powered directly from 5-60V DC supply.
* Compact board is the size of a Pi Zero (65mm x 30mm)

## Where can ESPRanger be used?

**ESPRanger** is ideal for STEM Education, Robotics, LoRa Projects, Amateur Radio, Measurements, Agriculture Projects, Makers and Hobbyists.

[As featured on Kickstarter](https://www.kickstarter.com/projects/ditronix/espranger-lora-gnss-gyro-accelerometer-rs485-esp32-c6?ref=2m69rr)

## The ESPRanger Boards


![ESPRanger Boards](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Datasheets%20and%20Information/ESPRanger%20SDK%20Boards.png)

## Overview of Features


![ESPRanger Overview](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Datasheets%20and%20Information/ESPRanger%20-%20Topology%20Overview.png?raw=true)


![ESPRanger - Topology Overview](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Datasheets%20and%20Information/ESPRanger%20-%20Topology%20Overview.png?raw=true)


## Availability

**ESPRanger** is available for purchase wither via:
* ditronix.net website [shop](https://ditronix.net/)
* [eBay](https://www.ebay.co.uk/sch/i.html?_saslop=1&_ssn=ditronixuk&_dmd=2) 

Any queries, please contact me [github.support@ditronix.net](mailto:github.support@ditronix.net)

## Feature Overview

### **What is ESPRanger?**

**ESPRanger** is a compact and powerful STEM Community board which is designed for LoRa (Long Range wireless communication), with GNSS (Global Navigation Satellite System) and IMU (Accelerometer and Gyroscope).  Essentially a great compact Swiss-army-knife LoRa GPS Tracker and IMU project.

![ESPRanger](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Datasheets%20and%20Information/ESPRanger%20Hand.jpg)

![Lora Topology Overview](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/blob/main/Datasheets%20and%20Information/DitroniX.net%20Lora%20Topology%20Overview.png)

### **Top Level Devices**

The purpose of **ESPRanger**, is to provide a very compact board which includes the below main features:

 - **Espressif ESP32-C6**
	 - WiFi, Bluetooth, Zigbee and Thread
 - **EByte E22-900MM22S**
	 - LoRa SX1262 module for 850MHz through to 930MHz
	 - TX 22 dBm
	 - RX -146 dBm
 - **ATGM336H-5N**
	 - High performance multi-constellation GNSS receiver for GPS, Galileo, QZSS and BDS
 - **ST LSM6DSL**
	 - IMU with 3D Digital Accelerometer and 3D Digital Gyroscope
 - **Chipanalog CS48520AD**
	 - Industry Standard RS-485 interface
 - **TI TMP102**
	 -Digital Temperature
 - **Siproin SSP9481**
	 -5 to 60V DC SMPS for wide ranging power input, providing a stable 5V
 - **OnSemi NCP167BMX330**
	 -5V to 3V3 DC SMPS	 
 - **EEPROM P24C64C**
	 -64Kbit storage
	 -Two EEPROMs are included, one for ATGM336H and one for the ESP32-C6.

### **Where can ESPRanger be used?**

The **ESPRanger** board can be used in a wide range of projects and installations such as:

-   Agriculture
-   Animal Monitoring
-   Automation
-   Commercial
-   Drones
-   Emergency Response
-   Factories
-   Farms
-   FPV Radio Controlled Vehicles
-   Greenhouses
-   Homes
-   Industry
-   Livestock Monitoring
-   LoRa GPS Tracker
-   Makers
-   Mapping
-   Modelling
-   Off Grid Systems
-   Robotics
-   Scientific Research
-   Security
-   Shipping
-   Smart systems
-   Solar Farms
-   STEM Education
-   Surveillance
-   Surveying
-   Tracking
-   Wind Farms

## Features

### **Radio and U.FL**

**ESPRanger** main MCU is the ESP32-C6 which includes a powerful radio module, opening up a range of IoT applications that include:

#### Wi-Fi 6

-   2.4 GHz (2400 ~ 2483.5 MHz)
-   802.11ax (20 MHz bandwidth)
-   802.11b/g/n (20/40 MHz bandwidth)
-   CE Max EIRP 19.81 dBm

#### Bluetooth

-   2.4 GHz (2400 ~ 2483.5 MHz)
-   Bluetooth LE
-   Bluetooth 5.3
-   Bluetooth Mesh
-   CE Max EIRP 18.46 dBm

#### [Thread](https://www.threadgroup.org/) 1.4

-   2.4 GHz (2405 ~ 2480 MHz)
-   802.15.4
-   Thread Mesh
-   CE Max EIRP 10.29 dBm

#### [Zigbee](https://csa-iot.org/) 3.0

-   2.4 GHz (2405 ~ 2480 MHz)
-   802.15.4
-   Zigbee Mesh
-   CE Max EIRP 10.40 dBm

Zigbee and mesh are expanding in an range of home, farming and industrial applications, so will be interested to see how this develops over time.

Using a mix of Ethernet and Zigbee, installations could offer remote mesh systems, with a mix of communications technologies.

### **LoRa and LoRaWAN**

The main focus of the **ESPRanger** board was sensor flexibility and the ability to send this data to the outside world.  LoRa provides a Long Range wireless communication technology.

The **ESPRanger** includes an EByte E22-900MM22S LoRa module, with Semtech SX1262.  This module covers 850 to 930MHz, so allowing the ESPRanger to work in many countries around the World.  

Example [bands](https://www.thethingsnetwork.org/docs/lorawan/frequencies-by-country/):

-   AS923 (AS1) band (920-923 MHz) in Japan, Malaysia, Singapore
-   AS923 (AS2) band (915–928 MHz) in Asia
-   AU915 band (915–928 MHz) in South America
-   CN779 band (779-787 MHz) in China
-   EU868 band (863–870 MHz) in Europe 
-   IN865 band (865-867 MHz) in India
-   KR920 band (920-923 MHz) in Korea
-   RU864 band (864-870 MHz) in Russia
-   US915 band (902–928 MHz) in North America

LoRa networks supported include [TTN](https://www.thethingsnetwork.org/), [Helium](https://www.helium.com/iot), [SkyNet](https://www.skynetiot.io/), [Meshtastic](https://meshtastic.org/), [MeshCore](https://meshcore.co.uk/) and [ChirpStack](https://www.chirpstack.io/).

### LoRa Local Networks

A LoRa network can be local and self contained.  This includes 'private' networks for company or farm usage.  Examples are:

-   ChirpStack (Open-source LoRaWAN)
-   Meshtastic (Open source, Off-grid, Decentralized, Mesh network)
-   MeshCore (Open source, Multi Platform System)

ChirpStack is an open-source LoRaWAN Network Server, providing a private network. or an integrated network with the wider LoRaWAN such as TTN.

Meshtastic provides a way to connect nodes and propagate messages across an off-gride network.

#### Coverage Examples:

-   [TTN](https://ttnmapper.org/heatmap/)
-   [Helium](https://helium.coveragemap.net/heatmap/)
-   [SkyNet](https://www.skynetiot.io/en/coverage)
-   [ThingsIX](https://thingsix.coveragemap.net/heatmap/)
-   [Meshtastic](https://meshmap.net/) 
-   [Chirpstack](https://www.coveragemap.net/2024/02/28/mapping-with-chirpstack/)

An U.FL antenna connector is provided to allow internal or external antennas to be fitted.

### LoRa Direct to Satellite

The LoRa radio module in **ESPRanger**, operates from 850 MHz through to 930 MHz, so providing worldwide capability. This uses the LoRa module E22-900M22S, incorporating the Semtech SX1262.

This LoRa Wireless includes the expanded Satellite IoT range, enabling direct-to-satellite IoT connectivity.

![Lora Satellite Overview](https://github.com/DitroniX/DitroniX/blob/main/Files/DitroniX.net%20Lora%20Satellite%20Overview.png)

### **GNSS**

The  ATGM336H-5NR32 is a high-performance, low-power, multi-constellation GNSS module, which features 32 tracking channels to fully support positioning and navigation.  The **ESPRanger** supports:

 - American GPS
 - EU Galileo
 - Chinese BDS (Beidou)
 - Japanese QZSS
 - Satellite enhanced system SBAS (WAAS,EGNOS,GAGAN, MSAS)

A dedicated EEPROM has been included to allow the module to to store the almanac, which is a inventory of currently available satellites and their orbits.

An external optional plug-in CR2302 3V coin battery maybe added.

An U.FL antenna connector is provided to allow an internal, or external, antenna to be fitted.

### **IMU**

A requested feature by some users is an on-board Digital Accelerometer and Gyroscope.   The low power LSM6DSLTR has been included on the **ESPRanger** board.

A 3D accelerometer (or 3-axis accelerometer) is a sensor that measures acceleration, vibration, and shock in three orthogonal directions—X, Y, and Z—simultaneously.

This IMU is an always-on compact 3D device and offers low power but with excellent and extensive features.

The LSM6DSLTR  provides three electrical signals, one for each axis, representing the rate of speed change.  This is connected to the ESP32-C6, via I2C.


### **RS-485**

To interfacing to other devices shich Smart Meters, Devices and Smart Batteries which have an RS-485 MODBUS interface, the **ESPRanger** includes a standard industry interface which allows you to collect, or control, other devices on the RS-485 bus.

This RS-485 interface could also be used to control local CCTV on remote installations, or even send data from the **ESPRanger** board over a single twisted pair, up to around 1,200 meters (4,000 feet), in distance. Ideal for farms and remote installations.

### **Board Configuration**

[Two jumpers](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V?tab=readme-ov-file#board-configuration) are provided, which allow you to enable/disable the power to the GNSS and/or LoRa modules.

## **Features and Specifications**

The **ESPRanger** board main features and Outline Specifications:

#### **Board**

-   **Compact and Flexible Proven Design**
    -   Only 65mm x 30mm (Pi Zero size)
    -   Fully Populated and Tested
-   **Easy to interface and Program**
-   **Board Jumpers for Easy 'No Solder' Configuration**

#### **Devices and Interfaces**

-   **Espressif ESP32 C6**
    -   ESP32-C6-MINI-1U-N4 (IPEX U.FL MHF3 Antenna Connector)
    -   32-bit RISC-V MCU
    -   Single Core MCU up to 160 MHz
    -   Wi-Fi 6 | 2.4 GHz | 802.11ax | 802.11b/g/n
    -   Bluetooth | LE | 5.3 | Mesh
    -   Thread 1.4 | 802.15.4 | Mesh
    -   Zigbee 3.0 | 802.15.4 | Mesh
    -   4 MB Flash
    -   3 UARTS
    -   I2C
    -   SPI (2xCS)
    -   USB (Type C)
    -   ADC
    -   User LED
-   **TYPE C Interfaces (x2)**
    -   ESP32-C6 USB | JTAG | Debugging | 5V Supply
    -   UART (esp32-c6-devkitm-1 compatible) | CH343P | Serial Monitor | 5V Supply
-   **RS-485 CS48520D Interface**
    -   MODBUS or Other Protocol
    -   Selectable 120R Load Resistor
    -   Up to 20Mbps (limited only by the ESP32-C6)
    -   Driver with Current Limiter and Thermal Shutdown Protection
    -   Open, Short and Idle Bus Failsafe Protection
    -   Optional Ground for Shielded Cable to Asymmetrical TVS Diode
    -   Chipanalog Half-Duplex Transceiver
    -   EN/TXD LEDs
-   **24C64 EEPROM**
    -   Memory  64kbit (8192x8)
    -   Parameter Settings
    -   Logging
    -   P24C64C
    -   Two EEPROMS are on the board (ESP32-C6 and GNSS module)
-   **TMP102 Temperature**
    -   Ambient PCB Temperature Sensor
-   **FET Output**
    -   External control and switching
-   **GPIO**
    -   Single GPIO port for other interfacing.
-   **OLED I2C Interface**
    -   I2C Interface
    -   OLED I2C Connector
-   **WS2812B RGB LED**
    -   RGB Status LED
-   **SSP9481 Onboard SMPS Board Power Supply**
    -   5V From Either Type C USB
    -   Power taken from DC Input (Typically 4.5V to 60V)
    -   Absolute maximum of 75V DC Input
-   **Tactile Buttons**
    -   Reset Button
    -   User Programmable Button / PGM

### **Programming and Development**

Development is primarily supported through Visual Studio Code (VSCode and PlatformIO) and Arduino IDE. This also includes platforms like Home Assistant via ESPHome.

A range of libraries are already available which support the devices on the **ESPRanger** such as the:

-   ATGM336H
-   E22-900MM22S (SX1262)
-   EEPROM J1424C64
-   ESP32-C6
-   LSM6DSL
-   OLED Display
-   RS485
-   TMP102
-   WS2812

Code support is available in my existing [GitHub](https://github.com/DitroniX)  [code](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/tree/main/Code).

This is a worldwide community project and is able to be integrated in so many systems.


## Purchase

Check the DitroniX website for ESPRanger boards, kit options and compatible accessories. Check the eBay store for current listings.

<p align="center"><a href="https://ditronix.net/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/DitroniX%20Shop.png" alt="DitroniX Shop" width="49%"></a> <a href="https://www.ebay.co.uk/usr/ditronixuk"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/eBay%20Shop.png" alt="DitroniX eBay Store" width="49%"></a></p>

## Updates
-   26-01-05 - Both variants of ESPRanger, now in stock.
-   26-01-03 - ESPRanger boards have now shipped to fulfill all Kickstarter Pledges.  Many thanks to all.  
-   26-01-02 - ESPRanger boards have arrived in stock!.  These are being tested, kitted up and in the process of shipping of Kickstarter orders from today.
-   25-12-06 - Awaiting final surveys and addresses.  In Fabrication and Production 
-   25-11-30 - Await the backer payments, surveys and addresses. Prepare for manufacture and accessory items.  Kickstarter processes this 14 days after the campaign deadline. 
-   25-11-18 - The Kickstarter ESPRanger campaign successfully completed and backer surveys sent out. 
-   25-10-24 - Testing complete.  Launching on KickStarter [https://www.kickstarter.com/projects/ditronix/espranger-lora-gnss-gyro-accelerometer-rs485-esp32-c6](https://www.kickstarter.com/projects/ditronix/espranger-lora-gnss-gyro-accelerometer-rs485-esp32-c6?ref=2m69rr)
-   25-10-21 - The new ESPRanger Beta boards have arrived and in testing.  Looking and working Great!  
	- [https://youtube.com/shorts/PW6872vrIWQ](https://youtube.com/shorts/PW6872vrIWQ)
-   25-10-09 - Beta Boards production midway. PCBs fabricated and next stage going into SMT. Delay for China Holiday.
-   25-09-30 - Beta boards in production.  Testing will follow and then production boards ordered mid October.
-   25-09-26 - Beta boards ordered. Boards are the first layout but designed to hopefully be the final.
-   25-09-25 - Preliminary Information
-   25-09  - Alpha Testing, Schematics and Layout Topology

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](Code/) for firmware and sketches | [Discussions](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/discussions) for questions and feedback |
| [Datasheets and information](Datasheets%20and%20Information/) for hardware documentation | [Issues](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/issues) for bug reports and fixes |
| [Certification](Certification/) for project and component records | [Contact DitroniX](https://ditronix.net/contact/) |
| [Project wiki](https://ditronix.github.io/projects/espranger/) for setup and technical guidance | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)

<!-- codex-root-tree -->
## Firmware and code tree

```text
Code/
├── Arduino/
├── Home Assistant/
├── PlatformIO/
```

See `Code/` for the complete firmware and example sources.
<!-- /codex-root-tree -->
