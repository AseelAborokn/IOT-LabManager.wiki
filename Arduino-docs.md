# Main Functions
* void **setup()** {...} - runs once when you press reset or when you plug in the board, this function is used for initializing the pins.
* void **loop()** {...} - as the name suggests this function will run over and over again ..., this function holds the logic which you should run always.


# Built In Functions
## Digital I/O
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


### void digitalWrite(uint8_t pin, uint8_t val)
Configures the specified pin to behave either as an input or an output. See the Digital Pins page for details on the functionality of the pins.
> Input:
> 
> - pin = The number of the pin
> 
> - value = HIGH / LOW
>
> 
> If the pin has been configured as an OUTPUT with pinMode(), its voltage will be set to the corresponding value: 5V (or 3.3V on 3.3V boards) for > HIGH, 0V (ground) for LOW.
> 
> If the pin is configured as an INPUT, digitalWrite() will enable (HIGH) or disable (LOW) the internal pullup on the input pin. It is recommended to > set the pinMode() to INPUT_PULLUP to enable the internal pull-up resistor. See the Digital Pins tutorial for more information.
> 
> If you do not set the pinMode() to OUTPUT, and connect an LED to a pin, when calling digitalWrite(HIGH), the LED may appear dim. Without explicitly > setting pinMode(), digitalWrite() will have enabled the internal pull-up resistor, which acts as a large current-limiting resistor.
> 
> 
> Returns:
> Nothing

### int digitalRead(uint8_t pin)
Reads the value from a specified digital pin.
> 
> - pin = The number of the pin
> 
> Returns:
> HIGH / LOW
