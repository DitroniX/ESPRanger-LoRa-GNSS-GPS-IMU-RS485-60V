## Getting started

Open an example from this folder, read its local README and source configuration, select the matching board and port, install the required libraries, and upload using the documented serial settings.

## ESPRanger, LoRa GNSS-GPS IMU RS485 Wide Operating Voltage 5-60V SDK

<!-- ditronix-code-index -->
## Example index

**PlatformIO environment** · `esp32-c6-devkitm-1` (board `esp32-c6-devkitm-1`). Open the example folder containing `platformio.ini`. Build with `pio run -e esp32-c6-devkitm-1`, then add `-t upload` to upload.

### Getting started

| Example or folder | What it provides |
| --- | --- |
| [Bring Up Test WithTX](Bring%20Up%20Test%20WithTX/) | Check basic board initialization, pin assignments and serial output before testing individual peripherals. |

### Communications

| Example or folder | What it provides |
| --- | --- |
| [E22-900MM22S PingPong](E22-900MM22S%20PingPong/) | Test a direct LoRa link between compatible radios. |
| [E22-900MM22S RTTY](E22-900MM22S%20RTTY/) | Exercise radioteletype transmission with the radio module. |
| [E22-900MM22S TX APRS](E22-900MM22S%20TX%20APRS/) | Exercise transmission of an APRS test packet. |
| [E22-900MM22S TX Carrier Only](E22-900MM22S%20TX%20Carrier%20Only/) | Generate an RF carrier for bench testing at the configured frequency. |
| [E22-900MM22S TX Packet Test](E22-900MM22S%20TX%20Packet%20Test/) | Transmit a LoRa test packet and verify it on a compatible receiver. |

### Files in this folder

- [PLEASE ENSURE LoRa ANTENNA OR LOAD IS CONNECTED!.txt](PLEASE%20ENSURE%20LoRa%20ANTENNA%20OR%20LOAD%20IS%20CONNECTED%21.txt)
<!-- /ditronix-code-index -->

------------

This folder contains Example Source Code.

  The purpose of the test code is to cycle through the various main functions of the board, as shown below, as part of board bring up testing.

  PlatformIO code will automatically load required libraries and configure board.   See platformio.ini for information,
 
  This test code is OPEN SOURCE and formatted for easier viewing.  Although is is not intended for real world use, it may be freely used, or modified as needed.
  It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

[Project README](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V#readme)

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/tree/main/Code) for firmware and sketches | [Discussions](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/discussions) for questions and feedback |
| [Datasheets and information](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/tree/main/Datasheets%20and%20Information) for hardware documentation | [Issues](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/issues) for bug reports and fixes |
| [Certification](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/tree/main/Certification) for project and component records | [Contact DitroniX](https://ditronix.net/pages/contact) |
| [Project documentation](https://ditronix.github.io/projects/espranger/) · [Product brochure](https://ditronix.github.io/projects/espranger/brochure/) | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

## Reference documents

- [Board devices and functions](https://github.com/DitroniX/ESPRanger-LoRa-GNSS-GPS-IMU-RS485-60V/wiki/Board-Devices-and-Functions)
