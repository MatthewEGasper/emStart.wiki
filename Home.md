# emStart Product Vision
This is everything that emStart will become! The project will start out small and get upscaled as needed for different applications. The ultimate goal is to create an open-source system that can be reproduced by others and used for research and development of satellite radio telescopes. The hardware mostly serves as a demonstration of the state of the system, as the signal attenuation will be performed through software, and thus only software is required to implement the SRT radio software for testing.

### Description
This is an emulating system for an existing small radio telescope (SRT). The SRT hardware and software are both open-source, developed by MIT Haystack Observatory. The current system works, but can be improved. To improve it, we need to be able to receive the radio signal at a specific time. Unfortunately, this is not possible for the real SRT system as the signal comes from space, so it is not available on demand. To make is available immediately, we need to build an emulator for the radio signal. 

This emulator should have the following functions:
1. Emulate the radio signal based on antenna position.
2. Emulate the rotation of the Earth.
3. Emulate the control of the antenna.

### Product Components

#### Earth
- Pan-tilt system to move the "Earth".
- Servo controller.

#### Ground Station
- Pan-tilt system to move the antenna.
- Servo controller.
- Small patch antenna.
- Programmable attenuator to emulate antenna directionality.
- Software-defined radio (SDR) for receiving signal from antenna.
- Computer running SDR software.

#### System in Space
- Small patch antenna.
- Software-defined radio (SDR) for transmitting space signal to antenna.
- Computer running SDR software.