## Shortcomings and notes about the design
- Note that the display should be positioned vertically, otherwise it's more likely for the dots to fail to flip.
- To save space and time, both board and display logic is 3.3V. This is not an issue except for the LED drivers. Those drivers require 5V and running them at 3.3V is out of spec. This manifests itself in some barely visible artifacts - some leds are very dimly lit when off. Personally I don't like the leds anyway, they are ugly and make the display less readable in daylight so I'll probably desolder them and add an option to add led lights to the enclosure. I find it quite unfortunate that the manufacturer didn't use leds with colored lens... one way to deal with the leds is to paint them green with permanent marker, this makes them much less distracting & keeps them working.
- The board takes advantage of all available STM32 GPIOs and performance which I'm quite happy about. 
- Note for V3X board: Two extra GPIOs previously used for crystal can now be taken advantage of.

## Component sourcing  
- Source the STM32 from known sites like LCSC / Mouser to avoid fakes.
- STM32F103C6T6 is now the recommended MCU and supports full functionality with the latest V3X firmware, this firmware is backwards compatible with V3 and V2.1 boards.
- STM32F103C8T6 (64K flash) and STM32F103CBT6 (128K flash) can also be used with STM32F103C8 version of the firmware.
- You can use substitutes for some of the components. See notes in the schematic.
- 1k resistors for the led indicators assume orange / amber / red color leds. If it's too bright, replace with a higher value.
- Use mini or micro 2A car fuse with appropriate fuse holder. See note in the schematic. Use well known brand fuses, safety first!
- 24V (2A) high quality power source is needed, recommended MeanWell GST60A24-P1J or alternative. You can also use 12V power source but the dots will be a little lazy.

## Assembly notes
- Double and triple check solder job of the high voltage drivers as well as make sure that the resistor arrays on the back side are soldered correctly. If you're not confident in your soldering skills, use lcsc assembly. This part is critical because a mistake in this area can and probably will damage your display (been there, done that).
- Don't forget to set the number of daisy-chained displays via onboard jumper. If you want to use more than 4 displays in series, you need to edit board firmware sketch.

## Assembly notes for V3 and V3X board
- Use good, quality components for the 24V -> 3.3V step-down.
- ESP8266 circuit is optional and is demarked on the PCB, you can skip it if you intend to use the board with a different MCU
- STM32 USB connector is also optional, if you don't want to mess with the firmware, you can just flash the STM32 via SWD once and that's it. (only applies to V3)
- Buttons can be ommited

## V3X vs V3 board difference
- V3X populates ESP-WROOM-02 module instead of less available ESP-M2 module used in V3. ESP-WROOM-02 also has 2M memory as opposed to 1M in ESP-M2.
- V3X has slightly improved layout and is simplified (removed crystal and secondary USB connector)
- V3X has added 4-pin JST connector for alternative power input. This can be more convenient with different enclosures or with BS110 displays as opposed to the barrel jack.

## Assembly notes for V2.1 board (deprecated)
- Solder F2 fuse *AFTER* you set output voltage of the buck converter to 5V, 1117 LDO won't be happy getting fed 24V.
- There are multiple USB connector footprints. You can solder them all for fun or you can pick one to solder that is easiest for you to reach in your project. This USB will only used for serial debugging so it's completely optional. You can solely use SWD to interface and flash firmware.
- Test the USB connector connection ideally with a test sketch before you solder the buck converter module... because you won't be able to reach there with a soldering iron after that.
- make sure to follow correct orientation, especially for the USB connectors because they are nightmare to fix.
