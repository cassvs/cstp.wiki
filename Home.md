### Welcome to the `cstp` wiki!
![Side view of cstp cart](https://user-images.githubusercontent.com/20286243/81596114-86d70180-9391-11ea-9d9e-521268ae6696.jpg)
`cstp` is a simple hardware and software platform for playing around with control theory. Currently, it's a small cart with a single motor, capable of driving only forward and backward. 

Testing videos: https://www.youtube.com/playlist?list=PLC65JMAcyt4caRChVTUMcsMYeSI-oOjGm

The hardware consists of:
- A brushed DC motor (mine used to be a CDROM tray motor)
- An H-bridge driver for the motor
- An optical quadrature encoder (mine is made from salvaged ball-mouse parts)
- A microcontroller (I used a PIC, but an Arduino would do the job)
- A power source
- A chassis, wheels, gears, and bearings

This project was started out of boredom in the spring of 2020 ([historical context](https://en.wikipedia.org/wiki/COVID-19_pandemic) for future readers). It is not intended to be exactly reproducible: I threw this thing together with parts and materials I had available, with very little planning or forethought.

### Electronics
<img src="https://user-images.githubusercontent.com/20286243/81596109-850d3e00-9391-11ea-8618-3c7906db4fc3.jpg" alt="Microcontroller board" height="200"> <img src="https://user-images.githubusercontent.com/20286243/81596124-88a0c500-9391-11ea-8a73-db273a9aa9d2.jpg" alt="Motor driver board" height="200">

The controller and motor driver PCBs (left and right above) were left over from a previous project. The controller is a PIC16F690, an 8-bit microcontroller with PWM outputs, timers, hardware UART, interrupts, and a maximum speed (using the internal clock generator) of 2 MIPS. The motor driver is an H-bridge using IRF5305 and 530N MOSFETs and a TC4469 MOSFET switching buffer. It could easily drive a much bigger motor than the one I'm using: a salvaged CDROM tray motor, which has a stall current of about 600mA and a free speed of nearly 12000RPM. There are two independent power supplies on the cart: a regulated 5V line for the controller and other electronics, and an unregulated 6-8V supply for the motor.

### Encoder
<img src="https://user-images.githubusercontent.com/20286243/81596117-876f9800-9391-11ea-8f5a-531a3bf9bb49.jpg" alt="The encoder with cover removed" height="200">
<img src="https://user-images.githubusercontent.com/20286243/81596120-88082e80-9391-11ea-916c-b93a0873361c.jpg" alt="Closeup of the encoder preamp" height="200">

The controller receives position and velocity feedback from an optical quadrature encoder, which consists of a two-lobed interrupter disc which rotates between the emitter and detector of an infrared optical sensor, which was salvaged from an old ball-style computer mouse. The detector half of the sensor contains two offset photodiodes, which detect the shadow of the edge of the disc, proving information about the velocity and direction of the motor shaft. The two photodiode signals are passed through the preamp board (above, right), which amplifies the signals to 5V logic levels using a 4069UBE CMOS inverter IC. The preamp board also contains the adjustable constant current driver for the sensor's IR emitter LED.

Below is an image of the flexible coupling I used to connect the motor and encoder shafts, made from the bendy section of a plastic drinking straw. 

<img src="https://user-images.githubusercontent.com/20286243/81596128-88a0c500-9391-11ea-89d1-d194810bfe1f.jpg" alt="Bendy-straw shaft coupling" height="200">