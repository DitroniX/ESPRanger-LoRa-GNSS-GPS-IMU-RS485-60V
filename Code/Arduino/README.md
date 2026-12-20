## Getting started

Open an example from this folder, read its local README and source configuration, select the matching board and port, install the required libraries, and upload using the documented serial settings.

## ESPRanger, LoRa GNSS-GPS IMU RS485 Wide Operating Voltage 5-60V SDK

<!-- ditronix-code-index -->
## Example index

**Arduino IDE board** · Select **ESP32C6 Dev Module** under **Tools → Board → ESP32 Arduino**. Open the example sketch and select the connected port.

### Getting started

| Example or folder | What it provides |
| --- | --- |
| [Comm Port Test](Comm_Port_Test/) | Check which serial port is available and confirm console output. |
| [GetMAC Serial Test](GetMAC_Serial_Test/) | Print the Wi-Fi MAC address and ESP chip identifier on the serial console. |
| [Initialise Ports](Initialise_Ports/) | Check basic board initialization, pin assignments and serial output before testing individual peripherals. |

### Metering and calibration

| Example or folder | What it provides |
| --- | --- |
| [ADC Test](ADC_Test/) | Read the configured analogue input and inspect the reported values. |

### Inputs, outputs and I²C peripherals

| Example or folder | What it provides |
| --- | --- |
| [EEPROM Test](EEPROM_Test/) | Exercise EEPROM access. Check the sketch for writes before running on a board with saved settings. |
| [FET GP2 Test](FET_GP2_Test/) | Switch the configured FET output during bench testing. |
| [I2C Port Scanner Test](I2C_Port_Scanner_Test/) | List addresses that acknowledge on the I²C bus. |
| [IMU Test](IMU_Test/) | Exercise the inertial sensor and inspect its readings. |
| [LED GP22 LED Test](LED_GP22_LED_Test/) | Exercise the named onboard indicator LED. |
| [Multiple RGB LEDS](Multiple_RGB_LEDS/) | Exercise the addressable RGB LED output. |
| [RGB LED GPIO Test](RGB_LED_GPIO_Test/) | Exercise the GPIO named in the sketch. |
| [RGB LED Test](RGB_LED_Test/) | Exercise the addressable RGB LED output. |
| [TMP102 Test](TMP102_Test/) | Read temperature from the TMP102 sensor. |

### Communications

| Example or folder | What it provides |
| --- | --- |
| [DMX Parameter Scanner](DMX_Parameter_Scanner/) | Scan DMX parameters in the test setup. |
| [DMX Scanning TX](DMX_Scanning_TX/) | Exercise DMX transmission. |
| [GNSS Comms Test](GNSS_Comms_Test/) | Check communication with the GNSS module over its serial port. |
| [GNSS RX Test OLED](GNSS_RX_Test_OLED/) | Receive GNSS serial data and exercise the OLED readout. |
| [LoRa Module Carrier Test](LoRa_Module_Carrier_Test/) | Generate an RF carrier for bench testing at the configured frequency. |
| [LoRa Module Morse Test](LoRa_Module_Morse_Test/) | Transmit a Morse-code test signal. |
| [LoRa Module RTTY Test](LoRa_Module_RTTY_Test/) | Exercise radioteletype transmission with the radio module. |
| [LoRa Module Spectrum Scan Test](LoRa_Module_Spectrum_Scan_Test/) | Use the SX1262 spectrum-scanning example to inspect radio activity. |
| [LoRa Module TX Packet Test](LoRa_Module_TX_Packet_Test/) | Transmit a LoRa test packet and verify it on a compatible receiver. |
| [LoRa Point to Point Test](LoRa_Point_to_Point_Test/) | Test a direct LoRa link between compatible radios. |
| [RS-485 GPIO Test](RS-485_GPIO_Test/) | Check GPIO signals associated with the RS-485 interface. |
| [RS 485 Comms RX Test](RS_485_Comms_RX_Test/) | Receive RS-485 traffic and report incoming data on the serial console. |
| [RS 485 Comms TX Test](RS_485_Comms_TX_Test/) | Send a test message over RS-485 and check it at a receiving device. |

### Display and storage

| Example or folder | What it provides |
| --- | --- |
| [OLED Test](OLED_Test/) | Exercise the OLED display and verify the output shown. |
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
