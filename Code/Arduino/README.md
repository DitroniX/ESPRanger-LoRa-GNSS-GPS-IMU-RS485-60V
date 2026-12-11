## ESPRanger, LoRa GNSS-GPS IMU RS485 Wide Operating Voltage 5-60V SDK

<!-- ditronix-code-index -->
## Example index

Open the selected sketch from its own folder in Arduino IDE. Use the board, libraries and serial settings specified in the sketch or its own README, then select the board and port before uploading.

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

## **Further Information**

Additional information, and other technical details on this project, may be found in the related repository pages.

**Repository Folders**

 - **Code** *(Code examples for Arduino  IDE, Raspberry Pi and PlatformIO)*
 -  **Datasheets and Information** *(Component Datasheets, Schematics, Board Layouts, Photos, Technical Documentation)*
 - **Certification** *(Related Repository Project or Part, Certification Information)*

**Repository Tabs**

 - **Wiki** *(Related Repository Wiki pages and Technical User Information)*
 - **Discussions** *(Related Repository User Discussion Forum)*
 - **Issues** *(Related Repository Technical Issues and Fixes)*

***

We value our Customers, Users of our designs and STEM Communities, all over the World . Should you have any other questions, or feedback to share to others, please feel free to:

* Visit the related [Project](https://github.com/DitroniX?tab=repositories) *plus the related* **Discussions** and **Wiki** Pages.  See tab in each separate repository.
* **Project Community Information** can be found at https://www.hackster.io/DitroniX
* [DitroniX.net Website - Contact Us](https://ditronix.net/contact/)
* **Twitter**: [https://twitter.com/DitroniX](https://twitter.com/DitroniX)
* [Supporting the STEM Projects - BuyMeACoffee](https://www.buymeacoffee.com/DitroniX)
*  **LinkedIN**: [https://www.linkedin.com/in/g8puo/](https://www.linkedin.com/in/g8puo/)

***Dave Williams, Maidstone, UK.***

Electronics Engineer | Software Developer | R&D Support | RF Engineering | Product Certification and Testing | STEM Ambassador

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

![DitroniX Supporting STEM](https://hackster.imgix.net/uploads/attachments/1606838/stem_ambassador_-_100_volunteer_badge_edxfxlrfbc1_bjdqharfoe1_xbqi2KUcri.png?auto=compress%2Cformat&w=540&fit=max)
