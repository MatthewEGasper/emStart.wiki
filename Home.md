    .            ___ _            _    .<br>
    .  ___ _ __ / __| |_ __ _ _ _| |_  .<br>
    . / -_) '  \\__ \  _/ _` | '_|  _| .<br>
    . \___|_|_|_|___/\__\__,_|_|  \__| .<br>
    .                                  .<br>

# emStart Product Vision
This is everything that emStart will become! The project will start out small with a small radio telescope and get upscaled as needed for different applications. The ultimate goal is to create an open-source system that can be reproduced by others and used for research and verification of satellite communications.

## Description
This is an emulating system for an existing small radio telescope (SRT). The SRT hardware and software are both open-source, developed by MIT Haystack Observatory. The current system works, but can be improved. To improve it, we need to be able to receive signals at the time we want. Unfortunately, this is not possible for the real SRT system as the signal comes from space and they are not available on demand. To have on-demand signals, we need to build an emulator for the space signals. 

This emulator should have the following functions:
1. Emulate the space signals.
2. Emulate the rotation of the Earth
3. Emulate the control of the directional antennas.

This emulator can also be used in the development and debugging of the satellite transceivers.

## Product Components

### Earth
- A 6-DOF robotic arm to move the "Earth".
- A control station for the 6-DOF robotic arm.

### Ground Station
- A "piece of Earth" (which can be a piece of board) to mount the ground-based antenna system.
- A 2D antenna rotator for the ground station antenna.
- A small antenna (patch antenna or helical antenna) for the ground station.
- An SDR for receiving and transmitting (if needed).
- An RPi 4 for the SDR and the antenna rotator, which is very likely RTL-SDR for the case of SRT.

### System in Space
- A fixed antenna.
- A software-defined radio (SRD) for transmitting space signals (and receiving if needed, as for the case of receiving a signal from a ground-based satellite transmitter).
- A computer for the SDR. This SDR may have to have GPSDO (GPS disciplined oscillator for high accuracy signal source) for the case of satellite comm. Otherwise, it can be a readily available lost-cost solution HackRFOne.