### There are 2 main functions you should know about:
* void **setup()** {...} - runs once when you press reset or when you plug in the board, this function is used for initializing the pins.
* void **loop()** {...} - as the name suggests this function will run over and over again ..., this function holds the logic which you should run always.


# Built In Functions -
### void pinMode(uint8_t pin, uint8_t mode)
Configures the specified pin to behave either as an input or an output. See the Digital Pins page for details on the functionality of the pins.
> Input:
> 
> - pin = The number of the pin
> 
> - mode = OUTPUT / INPUT / INPUT_PULLUP
> 
> Returns:
> Nothing


