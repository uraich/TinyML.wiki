# The ESP32-S3-FN8 CPU board
This board is used for all TinyML demos except of the _magic wand_ example. Apart from the ESP32-S3-FN8 CPU with 8 MB of PSRAM and 16 MB of flash, it has numerous external devices on board:
* a user programmable LED
* a switch that can be used by client programs
* a rgb neopixel
* an OV2640 camera
* a sd card holder. This can be used to store images taken by the OV2640 camera 
* a MSM261S4030H I2S microphone
With all these external devices the ESP32-S3-FN8 CPU board is ideally suited to run the TinyML demos.

Here is a photo of the board together with the pinout for external connections, which are not used be the TinyML programs however.
![the esp32-s3-fn8 CPU](images/esp32-s3-fn8.png)

... and the pinout

![esp32s3fh4r2_pinout.png](images/esp32-s3-fn8_pinout.png)

The product briefing shows the location of the external devices on the CPU card.

![product briefing](images/product_briefing.png)

## The Pin connections
In order to program the individual devices the pinout must be known. Unfortunately these details can only be found on the circuit diagram. I extracted them and list them here. First the LEDs and the switch:

| device | name on the circuit diagram | GPIO number |
|:------:|:---------------------------:|:-----------:| 
| user LED | LED1 | 34 |
| neopixel | LED3 | 33 |
| push button switch | SW1 | 35 |

### The camera interface:
| Name on the circuit diagram | OV2640 Pin name | GPIO number |
|:---------------------------:|:---------------:|:-----------:|
| Y2 | D0 | 5 |
| Y3 | D1 | 3 |
| Y4 | D2 | 2 |
| Y5 | D3 | 4 |
| Y6 | D4 | 6 |
| Y7 | D5 | 8 |
| Y8 | D6 | 9 |
| Y9 | D7 | 11 |

### The SD card:
| Pin number of SD card holder | Pin name on SD card holder | SPI pin name | GPIO number |
|:----------------------------:|:--------------------------:|:------------:|:-----------:|
| 1 | DAT3/CS | SS (CS) | 38 |
| 2 | CMD/DI | MOSI | 39 |
| 3 | VSS1 | GND | |
| 4 | VDD | 3.3V | |
| 5 | CLK/SCK | CLK | 42 |
| 6 | VSS2 | GND | |
| 7 | DAT0/DI | MISO | 41 |
| 8 | DAT1/IRQ | |  40 |
| 9 | DAT2/NC | | 37 |
 
