## USB connectors
There are multiple USB footprints available, populate those that suit your usecase or none of them. Pay attention to solder them on the correct side of the board, this is not easy to undo!

## ESP8266
ESP-01 or custom ESP daughter board (gerber file + schematic included) can be used. Custom ESP module can be used for easy debug as it has USB connector and nodeMCU autoreset. The custom module doesn't have it's own power supply so you need to power the board from 24V or the main USB connector. 100uF-500uF C22 is recommended if using ESP8266 and/or SCD40 CO2 sensor.

## 24V to 5V Buck converter
Make sure to set output voltage to 5V before soldering it to the board or solder before F2 is populated!

## Daisy chain jumper
There are two jumpers (A and B), which can be used in combination to select number of chained displays (1-4). Combinations are noted on the board. In theory you can use up to 8 displays but you have to modify the board firmware. STM32F103C6 also probably won't have enough memory so use a variant with higher memory.

## Leds
1. BUSY - self explanatory
2. LEDS - indicator of LEDs ON/OFF state
3. SRCE - Current sourcing indicator for the flip dots
4. SINK - Current sinking indicator for the flip dots

Toggling Source and Sink simultaneously will destroy the board and/or driver chips on the display. Don't change the board FW unless you know what you're doing or you have some spare STM32 and driver chips and good soldering skills.