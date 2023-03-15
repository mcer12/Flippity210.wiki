
## Component sourcing  
- Source the STM32 from known sites like LCSC. Since the STM32 shortage during pandemic, there's alot of clones and counterfeit chips. Those may or may not work, some can work *mostly* but not quite.
- Even though the schematic says STM32F103C8T6 (64K flash), you can use higher memory versions, you can also use STM32F100 series equivalent which lacks USB support. You can use STM32F104C6T6 (Only 32K flash) but make sure to get a non-fake part and you will have to omit USB support to free up memory so I don't recommend this.
- You can use alternatives for some of the components. See notes in the schematic.
- 1k resistors for the led indicators assume orange / amber color leds. Should also work fine for red color leds.
- In general, sourcing from aliexpress is not the safest bet.
- Use mini or micro 1A-2A car fuse with appropriate fuse holder. See note in the schematic.
- 24V (2A or more) high quality power source is needed, recommended MeanWell GST60A24-P1J or alternative. You can also use 12V power source but tweaks to the firmware need to be made for longer pulses and the dots will more often fail to flip.


## Assembly  
- Double and triple check solder job of the high voltage drivers as well as make sure that the resistor arrays on the back side are soldered correctly. If you're not confident in your soldering skills, use lcsc assembly. This part is critical because a mistake in this area can and probably will damage your display (been there, done that).
- Solder F2 fuse *AFTER* you set output voltage of the buck converter, 1117 LDO won't be happy getting fed 24V.
- There are multiple USB connector footprints. You can solder them all for fun or you can pick one to solder that is easiest for you to reach. This USB will only used for serial debugging so it's completely optional. You can solely use SWD to interface and flash firmware.
- Test the USB connector connection ideally with a test sketch before you solder the buck converter module... because you won't be able to reach there with a soldering iron after that.
- make sure to follow correct orientation, especially for the connectors because they are nightmare to fix.
- The daisy chaining jumper is not used currently, this can change in the future.