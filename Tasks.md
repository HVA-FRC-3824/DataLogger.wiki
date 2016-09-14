# Proposed tasks for the project

Each task should be performed and the procedure and results documented on the [Results](Results) page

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
1. Create a new logging class on the RoboRIO that implements the simplest logging API
1. Create a robot program that uses this logging API to send 5 different messages to the data logger
  - TEST:
    - did the 5 messages appear in the logging file, with the correct time stamps
1. Add the subscribed logging API
1. Create a robot program that uses the subscribed API to log some data
  - TEST:
    - did the subscribed data get correctly logged?
    - did the original data also get logged?

To Be Continued...