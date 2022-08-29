
## ESP32

|  VS1053  |   Comment                                   | ESP32  | ESP8266
|----------|---------------------------------------------|------------------
| SCK      | SPI Serial Clock                            | 18     |  D5
| MISO     | SPI Master Input ← Slave Output             | 19     |  D6
| MOSI     | SPI Master Output → Slave Input             | 23     |  D7
| (X)CS    | SPI Chip Select/ Configured in Sketch       | 5      |  D1
| (X)DCS   | Data Chip Select: Configured in Sketch      | _16_   |  _D0_
| DREQ     | Data Request: Configured in Sketch          | _4_    |  _D3_
| XRST     | Hardware Reset Pin: low=reset               | _15_   |  _RST_
| 5V       | Power Supply                                | 5V     |  5V
| GND      | Ground                                      | GND    |  GND


