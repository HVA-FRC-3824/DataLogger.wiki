# Tasks

These are the proposed tasks for the project

1. Load and run the sample code for the LCD and Touchscreen
1. Load and run the sample code for the DataLogger board
  - note whether the sample code includes a real time stamp in the recorded logs
1. Figure out how to set the real time clock
1. Figure out how to read the real time clock
1. Figure out how to write data to the microSD card on the LCD/Touch board
1. Identify the hardware interfaces
  - what interface is used between the RoboRIO and the LCD/Touch
    - does the microSD card use the same interface?
  - what interface is used between the RoboRIO and the DataLogger
  - what interface(s) remain available
    - remember that SPI and I2C are multi-drop busses whereas UART is not
1. Design and Document the architecture
  - Identify and document all of the hardware interfaces and what data will be transferred over each interface
  - Identify and document which SD card slot will be used
1. Design the protocol to be used between the RoboRIO and the RIODuino
1. Design the logging API
1. Implement code to parse the defined protocol and store entries in a log file on the SD card
  - TEST: 
    - hand code some (3 or 4) byte arrays according to the protocol
    - create a 20 iteration loop that uses these byte arrays as input to the parser
    - you should end up with 20 entries in the log, with time stamps and containing the correct messages
1. Implement code to receive data from the RoboRIO on the chosen interface according to the defined protocol
