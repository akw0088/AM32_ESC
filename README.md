# AM32_ESC
AM32 4in1 ESC

So, figure if I make a flight controller the next logical step is to make an 4in1 Electronic Speed Controller (ESC)

So, each of the four motors gets:

    Six Mosfets (two for each of the three phases) which drives the motors

    A motor driver IC, which connects the FET gates to the MCU

    A STM32 MCU, which drives the motor driver using PWM, who in terms gets commands over DSHOT

    A Current Sense Amplifier to measure the current through the FETs for telemetry
    
    There is also a resistor network for back EMF sensing


Relatively simple in comparison to the flight controller, but the components I have chosen initially seem way too big to fit in between 30.5x30.5 mounting holes (Using a 35mm x 35mm PCB currently)

So I'll need to choose new fets, current sense resistors, a different STM32 package etc


Referenced:
https://wiki.am32.ca/development/Hardware-Design.html


