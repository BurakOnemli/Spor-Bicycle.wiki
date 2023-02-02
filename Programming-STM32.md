##   HARDWARE
In order to program the STM32 I used SWD interface. Here you can see in the image a Nucleo board's ST link is used to program the STM32 on my PCB. Here is the wiring diagram for SWD interface

VDD->VDD_TARGET (Not used in this example. Target device is supplied by the battery)<br />
SWCLK->SWCLK<br />
GND->GND<br />
SWDIO->SWDIO

The rest of it is like programming a nucleo board.<br />
Here you can easily see an example that lights up the green led.

<img src="https://user-images.githubusercontent.com/64153101/216398559-50a7fc1d-1587-4f05-8942-50e05efa3767.jpeg" width="800" height="800">

##  SOFTWARE
### What did I pay attention to?
The software must be small enough to fit in 16kb flash memory.<br />
It should warn the user if the phone is not connected, the battery is low or the user is not using the bike for a long time.<br />
Program must be moduler.<br />
If someone wants to implement it, they should only change the library files.<br />
### How I solved the problems?<br />
I used registers instead of commonly used HAL library. <br />
I used leds and a buzzer to warn user.<br />
Program is written in libraries which consists of different modules such as UART and TIMER libraries.<br />

### What does the code do?
The code generates an interrupt every time the sensor's signal has a rising edge. In ISR a counter is incremented then to be used to calculate the speed and distance. A timer is used to generate an interrupt. The interrupt triggers every second and then set a flag. After the flag is set we calculate the speed and distance using these formulas.
x = v * t <br />
where x is equal to 2*pi*r <br /> 
We also know the t = 1/counter <br />
so the speed is 2 * pi * r * counter <br />
The formula for distance is x = v * t <br />
we know v = 2 * pi*  r * counter and t = 1 <br />
so x = 2 * pi * r * counter <br />

A duration must be defined to warn the user, that they are not using the bike. After that duration passes a buzzer will start beeping with a period of 1. <br />
If the phone is not connected the system will wait untill it is connected. User can easily understand the connection between both of them by looking the red or the green led. which represents the status of connection.

For more detailed information please look the code. 