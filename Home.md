# Welcome to the DataLogger wiki!

The purpose of this project is to build a DataLogger with real time timestamps for the RoboRio.  This is based on the RIODuino from RevRobotics and adds:

- a data logger board with a real time clock and standard SD card slot
- a second board with LCD, resistive touch and a microSD card slot.

The RIODuino is the heart of the DataLogger.  The real time clock from the data logger board provides the real time information while logging and will provide the time back to the RoboRIO.  The DataLogger must store the data on either a standard SD card or a microSD card.  The preference is to use a microSD card, but this will depend on the configuration of the boards.

The LCD and touch screen do not have any specific requirements for this project but can be used to display things such as:

- real time clock
- robot identity (e.g. Thing1 vs Thing2)
- robot battery voltage

Some of the decisions that need to be made include:

- hardware interface between RoboRIO and RIODuino
  - SPI, I2C or UART
  - SPI is preferred because it is capable of the highest speed
  - What interface does the LCD/Touch use, does it conflict with our choices
- SD card slot
  - Need to see if there are any conflicts on the stacked boards that would prevent the microSD card slot from being used
- What will be the protocol of the data passed between the RoboRIO and the RIODuino
- What will the data logging API look like?
  - explicit log call - e.g. LOG(message) - single message
  - autolog parameter - e.g. LOGSubscribe(battery voltage) - log the voltage every robot iteration 

### Go to the [Tasks](Tasks) page to see the proposed task list
