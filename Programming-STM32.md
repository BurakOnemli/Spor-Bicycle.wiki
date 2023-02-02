##   HARDWARE
In order to program the STM32 I used SWD interface. Here you can see in the image a Nucleo board's ST link is used to program the STM32 on my PCB. Here is the wiring diagram for SWD interface

VDD->VDD_TARGET (Not used in this example. Target device is supplied by the battery)
SWCLK->SWCLK

GND->GND
SWDIO->SWDIO

The rest of it is like programming a nucleo board.

<img src="https://user-images.githubusercontent.com/64153101/216398559-50a7fc1d-1587-4f05-8942-50e05efa3767.jpeg" width="800" height="800">

##  SOFTWARE
### What did I pay attention to?