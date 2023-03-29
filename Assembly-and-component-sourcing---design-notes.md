## Shortcomings and notes about the design
- Note that the display should be positioned vertically, otherwise it's more likely for the dots to fail to flip.
- To save space and time, both board and display logic is 3.3V. This is not an issue except for the LED drivers. Those drivers require 5V and running them at 3.3V is out of spec. This manifests itself in some barely visible artifacts - some leds are very dimly lit when off. Personally I don't like the leds anyway, they are ugly and make the display less readable in daylight so I'll probably desolder them and add an option to add led lights to the enclosure. I find it quite unfortunate that the manufacturer didn't use leds with colored lens... one way to deal with the leds is to paint them green with permanent marker, this makes them much less distracting & keeps them working.
- The board takes advantage of all available GPIOs and performance which I'm quite happy about.

## Component sourcing  
- Source the STM32 from known sites like LCSC. Since the STM32 shortage during pandemic, there's alot of clones and counterfeit chips. Those may or may not work, some can work *mostly* but not quite.
- Even though the schematic says STM32F103C8T6 (64K flash), you can use higher memory versions with the same footprint, you can also use STM32F100 series equivalent which lacks USB support. If you disable USB support, you can also use STM32F103C6T6 (Only 32K flash) which barely fits (takes 99% of memory :D). STM32F103C6T6 is a budget option as it's available for <$1 on aliexpress but the chips are probably fake (but hey, they work so no biggie).
- You can use alternatives for some of the components. See notes in the schematic.
- 1k resistors for the led indicators assume orange / amber color leds. Should also work fine for red color leds.
- In general, sourcing from aliexpress is not the safest bet.
- Use mini or micro 1A-2A car fuse with appropriate fuse holder. See note in the schematic.
- 24V (2A or more) high quality power source is needed, recommended MeanWell GST60A24-P1J or alternative. You can also use 12V power source but tweaks to the firmware need to be made for longer pulses and the dots will more often fail to flip.


## Assembly
- Double and triple check solder job of the high voltage drivers as well as make sure that the resistor arrays on the back side are soldered correctly. If you're not confident in your soldering skills, use lcsc assembly. This part is critical because a mistake in this area can and probably will damage your display (been there, done that).
- Solder F2 fuse *AFTER* you set output voltage of the buck converter to 5V, 1117 LDO won't be happy getting fed 24V.
- There are multiple USB connector footprints. You can solder them all for fun or you can pick one to solder that is easiest for you to reach in your project. This USB will only used for serial debugging so it's completely optional. You can solely use SWD to interface and flash firmware.
- Test the USB connector connection ideally with a test sketch before you solder the buck converter module... because you won't be able to reach there with a soldering iron after that.
- make sure to follow correct orientation, especially for the USB connectors because they are nightmare to fix.
- Don't forget to set the number of daisy-chained displays via onboard jumper. If you want to use more than 4 displays in series, you need to edit board firmware sketch.