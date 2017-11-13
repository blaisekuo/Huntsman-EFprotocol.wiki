aperture-test.ino - use this code to test a lens with an aperture diaphragm full open and step close test.
focus-test.ino - tests focus slewq to infinitiy and zero.

Using an Arduino Uno

Pin out:

GND
13 - CLK
11 - signal to lens
10 - VDD

When running the sketch, open a terminal in 19200 bps

send either a 0 or 1 to send commands to the lens for either of the test code.

Uses SPI.h

Talking to lenses requires downclocking the arduino, with the following lines:

  CLKPR = B10000000;
  CLKPR = B00000001;

Also settingthe SPI mode here:

SPI.beginTransaction(SPISettings(SPI_CLOCK_DIV128,MSBFIRST,SPI_MODE3));

spi tutorial:

http://tronixstuff.com/2011/05/13/tutorial-arduino-and-the-spi-bus/

