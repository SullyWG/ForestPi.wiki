# # Items and Materials

It was important for this project to follow multiple characteristics while still staying under the target price of 100 dollars. Maximising battery life to power the raspberry pi, for example had to be weighed in with the wattage of solar panels. High watt solar panels will charge up a battery quicker, while a bigger battery can hold power the Pi for multiple days during a cloudy period of time. These two pieces, the solar panel and battery ended up being the most expensive parts of the project but most important too. A middle point had to be chosen such that the battery could charge quickly while the battery was still large enough to run the Pi for multiple days without sunlight in the winter months.
## [Solar Charger/Battery](https://www.amazon.com/gp/product/B07Y83Y7QJ/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1) - $38
 In the end, a battery/solar charger device was picked that merged the two and battery life was favored over solar panel wattage because the bulk of forest fires occur from August-November when the sun is present for about 10 hours going into November. The panel provides a power of 60W at 1.2 A maximum which means that it would take about 20.833 hours to charge (25/1.2) a 25 AH battery. During a sunnny day, half of the battery can be charged which is sufficent enough to power the Raspberry Pi for 70 hours theoretically (the Raspberry Pi has a base power use of 180 mA), which should result in a net gain of power over time for the Raspberry Pi to be powered in most conditions, making it a reliable detector for forest fires.

## [Smoke Sensor](https://www.digikey.com/en/products/detail/sparkfun-electronics/SEN-17049/13252245) -$5

This smoke sensor is a small analog smoke detector that works by have an increasing resistance when smoke particles enter the detector. This results in a variable current through it which can be converted into a signal for the amount of smoke going through it. This will be picked up by the Raspberry Pi and used to determine if a forest fire may be occuring at the location of the detector. This specific model is a relatively cheap sensor which was found on Digikey.com

## [ADC](https://www.digikey.com/en/products/detail/microchip-technology/MCP3004-I-P/319417) (Analog to Digital Converter) - $2.40

An ADC is needed to turn the analog data provided by the smoke sensor, into a digital one which can be read by the Raspberry Pi. The Raspberry Pi has GPIO pins which can be used to interpret digital data sent by the ADC.

## [Raspberry Pi](https://www.adafruit.com/product/3708?gclid=Cj0KCQiAs5eCBhCBARIsAEhk4r41Mpg3ROXKTl8mW_LQNhBtX4cmh0yCfJNazsKKCirHmOXyFSgoHGYaAnmyEALw_wcB) (Model B+) -$14

An older version of the Raspberry Pi was used because I had one sitting around, but usually they can be picked up pretty cheaply, with the ideal model being a Raspberry Pi Zero. The Raspberry Pi Zero cost only about 14 dollars on Adafruit.com and is much more minimalist than the B+, leading to a lower power consumption and longer run time for the smoke detector.  

## General Electronics

For this project, multiple general electronic pieces were needed. These include resistors, jumper wires, a breadboard, and Pi cobbler. All of these except for the Pi cobbler can be found in a circuitry kit, while the Pi Cobbler is a device used to connect the GPIO pins of the Rasberry Pi to the smoke sensor so that the two can communicate with each other. Links to the specific source for all of these materials can be found below
*  [Pi Cobbler](https://www.adafruit.com/product/2028) - $7.95
*  [Resistors](https://www.amazon.com/gp/product/B016NXK6QK/ref=ppx_yo_dt_b_asin_title_o01_s01?ie=UTF8&psc=1) - $7
*  [Jumper Wires](https://www.adafruit.com/product/266) - $4
*  [Breaboard](https://www.amazon.com/HiLetgo-Solderless-Breadboard-Circuit-Prototyping/dp/B00LSG5BJK/ref=sr_1_12_sspa?dchild=1&keywords=breadboard&qid=1615231649&s=industrial&sr=1-12-spons&psc=1&smid=A30QSGOJR8LMXA&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUExWjZTSzhWV1hCMlVWJmVuY3J5cHRlZElkPUEwNTE1MTI1Mk0yUDBCMEg4WVRGQiZlbmNyeXB0ZWRBZElkPUEwMTA1NDc2MUs3NVpDQ0o5V09VVSZ3aWRnZXROYW1lPXNwX210ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU=) - $6

## Case 
The case for this project was 3d printed using THIS file. The case serves to protect the internal parts of the forest fire detector from the weather as it must be up all year round in the cold and in the sun. An box that is water tight could be used for this project with a hold drilled that connects the wires from the solar panel into the box, but the box must be placed in a location out of the sun to prevent any overheating of the circuitry to occur, which could result in broken circuitry or a fire if the battery was to overheat.

# Price
In the end, the overall price of the overall price came out to be 85 dollars for a single unit. This number of course doesn't account for the fact that many of it's pieces can be sourced easily from a electronics lab or spare parts at an electronics shop which would reduce the price greatly for the general electronics section. The bulk of the cost remains to come from solar charger, battery, and raspberry Pi which would need to be bought for every smoke sensor made, while the electronics parts are from sets with many pieces.
