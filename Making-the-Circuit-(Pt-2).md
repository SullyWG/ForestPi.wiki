## Provide power for the board

Two voltages were used in this project, with each running along a certain side of the board. Using the 3.3 V and 5 V pins on the Cobbler, create a ground and power supply on each side of the board as seen in the picture


![](https://cdn-learn.adafruit.com/assets/assets/000/030/456/large1024/sensors_raspberry_pi_mcp3008pin.gif?1455010861)
## Connect Wires for the ADC

On the ADC, the pins on the right side (when looking at it with the half circle on top), are used to transmit data to the Raspberry Pi in digital form, while the left side takes in analog inputs for a total of at least 8 different inputs/sensors. First we will set up all the outputs. The following wiring was used to connect the ADC to the Cobbler
*MCP3008 VDD to Raspberry Pi 3.3V
*MCP3008 VREF to Raspberry Pi 3.3V
*MCP3008 AGND to Raspberry Pi GND
*MCP3008 DGND to Raspberry Pi GND
*MCP3008 CLK to Raspberry Pi pin 18
*MCP3008 DOUT to Raspberry Pi pin 23
*MCP3008 DIN to Raspberry Pi pin 24
*MCP3008 CS/SHDN to Raspberry Pi pin 25
use this with combination of the following diagram to connect the ADC, a picture of the wires connected can be seen. This specific wiring is called a software wiring of the ADC.
![](![File_007](https://user-images.githubusercontent.com/54372562/111385732-39928300-8679-11eb-8ca9-986c29b3d677.jpeg))
## Connect Sensor
Connecting the sensor to the ADC will be relatively simple, but wires must be added to the sensor through soldering for it to work in the circuit. Unfortunately, this was a part I wasn't able to document with pictures as well. Nevertheless, a supplemental diagram can be seen below that shows the purpose of each pin on the sensor


![](https://components101.com/asset/sites/default/files/inline-images/MQ2-Gas-sensor-basic-wiring-details.png)
This translates to the wiring marked by tape in this picture which I will use to refer to when wiring the air sensor to the circuit. First off, power must be supplied to the MQ-2 sensor, this will be done by wiring all of one side of the sensors 6 pins to a 5V power, which the 5V column will be used for. Next, the other side of pins seen in the diagram will be wired. Wire the middle pin(D) to the first channel on the ADC. This wire is used to send data to the Pi. Next take any one of the remaining wires and connect it to the ground(B). Finally, the last wire will be connected to the ground in series with a 10K Ohm resistor. All of these steps can be seen below.
![Plugging in 5V wires](![File_009](https://user-images.githubusercontent.com/54372562/111385667-2384c280-8679-11eb-8aab-94578c2b8510.jpeg))
![Wire to ADC](![File_010](https://user-images.githubusercontent.com/54372562/111385669-241d5900-8679-11eb-8f1b-5d8263431997.jpeg))
![Providing ground for MQ-2](![File_011](https://user-images.githubusercontent.com/54372562/111385672-24b5ef80-8679-11eb-8102-7298f1af52c5.jpeg))
![Add 10K resistor, this will then go to the ground](![File_012](https://user-images.githubusercontent.com/54372562/111385674-254e8600-8679-11eb-8857-3e2f553fea61.jpeg))
![](![File_013](https://user-images.githubusercontent.com/54372562/111385676-25e71c80-8679-11eb-9ec2-fed2709a3467.jpeg))

##Connecting the breadboard to the Raspberry Pi

Lastly, all that needs to be done is connecting the circuit to the Raspberry Pi. This can be done by plugging the GPIO cable from the Cobbler to the Raspberry Pi. At this point you have a working air sensor, but code will need to be written for the Raspberry Pi to understand that a forest fire would be occuring.
![File_014](https://user-images.githubusercontent.com/54372562/111385679-267fb300-8679-11eb-8524-177dea928d8d.jpeg)