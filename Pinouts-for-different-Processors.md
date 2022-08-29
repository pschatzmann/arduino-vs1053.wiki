
## ESP32

|  VS1053  |   Comment                                   |
|----------|---------------------------------------------|
| SCK      | SPI Serial Clock                            |
| MISO     | SPI Master Input ← Slave Output             |
| MOSI     | SPI Master Output → Slave Input             |
| (X)CS    | SPI Chip Select/ Configured in Sketch       |
| (X)DCS   | Data Chip Select: Configured in Sketch      |
| DREQ     | Data Request: Configured in Sketch          |
| XRST     | Hardware Reset Pin: low=reset               |
| 5V       | Power Supply                                |
| GND      | Ground                                      |


| VS1053  | ESP8266 |  ESP32   |
|------------------------------|
|   SCK   |   D5    |   IO18   |
|   MISO  |   D6    |   IO19   |
|   MOSI  |   D7    |   IO23   |
|   XRST  |   RST   |   EN     |
|   CS    |   D1    |   IO5    |
|   DCS   |   D0    |   IO16   |
|   DREQ  |   D3    |   IO4    |
|   5V    |   5V    |   5V     |
|   GND   |   GND   |   GND    |
