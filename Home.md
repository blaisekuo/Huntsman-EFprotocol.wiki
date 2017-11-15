aperture-test.ino - use this code to test a lens with an aperture diaphragm full open and step close test. Send 0 or 1 on serial monitor.
focus-test.ino - tests focus slew to infinity and zero. send 0 to 0 and 1 to infiniti
focus-smallstep,ino - send 1 to move focus to infinity, then 0 a few times to step back to 0.

Using an Arduino Uno

Pin out:

GND
13 - CLK
11 - signal to lens
10 - VDD

When running the sketch, open a terminal in 19200 bps

Uses SPI.h

Talking to lenses requires downclocking the arduino, with the following lines:

  CLKPR = B10000000;
  CLKPR = B00000001;

Also settingthe SPI mode here:

SPI.beginTransaction(SPISettings(SPI_CLOCK_DIV128,MSBFIRST,SPI_MODE3));

spi tutorial:

http://tronixstuff.com/2011/05/13/tutorial-arduino-and-the-spi-bus/

